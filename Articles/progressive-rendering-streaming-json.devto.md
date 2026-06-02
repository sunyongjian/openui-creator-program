---
title: "Why You Can't Stream JSON: Progressive Rendering for Generative UI"
published: false
description: "Streaming text feels instant because partial strings are valid. Streaming JSON snaps in at the end because partial JSON is unparseable. That single fact is why streaming-first UI languages exist."
tags: generativeui, react, ai, webdev
canonical_url:
---
You added streaming to your AI app. Tokens arrive over Server-Sent Events, your chat bubble fills in word by word, and text feels alive. Then you tried to make the model return a UI — a chart, a form, a comparison table — and the streaming stopped helping. The user stares at a spinner for three seconds, the whole response lands at once, and the "interface" snaps into existence fully formed.

That gap is the subject of this article. Streaming text and streaming UI look like the same problem. They are not, and the reason comes down to one property of your data format: whether a half-finished response is something you can render or something you have to throw away.

## Text streams because text has no closing brace

When you stream text, every token you receive is already valid output. `"The"` is renderable. `"The refund"` is renderable. `"The refund for order"` is renderable. There is no point in the stream where what you have so far is broken. You append each token to the DOM and the user watches it grow.

This is why chat UIs felt magical in 2023 and why everyone copied them. The format — plain text — is monotonic. More tokens never invalidate what you already have.

The moment you want structured UI, you reach for the obvious format: have the model emit JSON describing the interface, parse it, and render it. Vercel's AI SDK popularized exactly this with structured output and generative UI helpers. It works. But it quietly gives up the property that made text streaming feel instant.

## Watch JSON break mid-stream

Here is a UI spec the way a model would emit it as JSON. Imagine the tokens arriving left to right:

```json
{
  "type": "Card",
  "props": { "title": "Refund Requests" },
  "children": [
    { "type": "Table", "props": { "rows": [
      { "order": "ORD-18392", "amount": 49.0
```

Now stop the stream right there, because that is what your renderer actually has at frame 40 of 120. Try to parse it:

```js
JSON.parse(partial) // SyntaxError: Unexpected end of JSON input
```

You get nothing. Not a partial card, not an empty table shell — nothing. JSON is only meaningful when it is complete. Every unclosed `{`, every dangling `[`, every string without its closing quote makes the entire document unparseable. The structure that makes JSON good for machines — strict, nested, fully delimited — is exactly what makes it impossible to render halfway.

So in practice, JSON-based generative UI does one of two things. Either it buffers the whole response and renders once at the end (the spinner-then-snap experience), or it ships a "partial JSON" parser that guesses at how to close the open braces on every token. The second option is real — libraries exist for it — but you are now maintaining a speculative parser that re-guesses the shape of the document dozens of times per second and can flip-flop the UI as its guesses change. You traded a blank screen for a flickering one.

The blank-screen tax is not a model-speed problem. A fast model still produces a 2,000-token UI description that your client refuses to show until the final token arrives.

## Streaming-first means partial is still valid

The fix is not a better JSON parser. It is a format where incomplete output is meaningful on its own.

This is the design decision behind OpenUI Lang, the format underneath the [OpenUI](https://github.com/thesysdev/openui) framework. OpenUI describes it as "a compact, streaming-first language for model-generated UI." The phrase that matters is *streaming-first*: the language is built so that a renderer can "emit UI incrementally as tokens arrive" instead of waiting for a complete document.

Conceptually, the same UI streams like this:

```
Card(title="Refund Requests"
  Table(rows=[
    Row(order="ORD-18392", amount=49.0
```

Stop at the same point. The difference is that a streaming-first parser does not need the closing delimiters to know what it has. The instant `Card(title="Refund Requests"` arrives, it knows: there is a Card, its title is set, its children are pending. It can render the card shell *now* — header, border, a skeleton where the table will be — and fill the table in as those rows stream. When `Row(order="ORD-18392"` arrives, it renders a row with a known order and a pending amount.

Nothing gets thrown away, because the parser treats "complete so far" as a first-class state instead of an error. More tokens refine the tree; they never invalidate it. That is the same monotonic property that made text streaming feel instant, recovered for structured UI.

![Streaming-first generative UI: the model emits OpenUI Lang tokens, the parser keeps a valid partial tree at every frame, and React renders a card shell, then rows, then values as they arrive](https://raw.githubusercontent.com/sunyongjian/openui-creator-program/article/progressive-rendering-streaming-json/assets/progressive-rendering-pipeline.svg)

The renderer's job, then, is to map that growing tree onto real components. In OpenUI's pipeline this is the React renderer in `@openuidev/react-lang`, whose job the docs describe plainly: "parse and render model output progressively in React as tokens arrive." The renderer holds a tree of nodes, each tagged with a component type and an ID, and re-reconciles as new tokens extend it.

## The token bill is the same decision

There is a second reason to stop streaming JSON, and it turns out to be the *same* reason wearing a different hat.

JSON is verbose. Every property is a quoted key, every value is delimited, every nesting level repeats `"type"` and `"props"` and `"children"`. The model pays for all of that in output tokens, and you pay for those tokens in latency and dollars.

OpenUI published a comparison across seven UI scenarios, measured with tiktoken on the GPT-5 encoder. OpenUI Lang came out **52.8% smaller than Vercel's JSON-render format** and 51.7% smaller than an alternative JSON encoding. A single contact form was 294 tokens in OpenUI Lang versus 893 in the Vercel JSON format — a **67.1% reduction**.

Treat those numbers as evidence, not a sales pitch, because the interesting part is *why* they line up with the streaming argument. Fewer tokens to describe the same UI means fewer tokens between the user's prompt and the first paint. The format that lets you render partial output is also the format that produces less output to begin with. Progressive rendering and token efficiency are not two features. They are one design decision — make the wire format compact and parseable-while-incomplete — seen from two angles.

This is the litmus test for any generative UI format you evaluate, OpenUI or otherwise: *can I render the first node before the last node arrives, and how many tokens did the model spend to describe a card?* If the answer to the first is "no," the second number is going to be large too.

## Designing components that render in pieces

A streaming format gets the data to your renderer in a useful shape. It does not automatically make your components handle being half-built. That part is on you, and it is worth getting right whether or not you ever adopt OpenUI — any progressive UI system, including your own hand-rolled one, needs these.

**Design every component to render with missing props.** A progressively rendered `Table` will exist for a few hundred milliseconds with a title and zero rows. A `Chart` will exist before its data array is populated. If your component throws on `rows={undefined}`, the stream renders a crash instead of a skeleton. Give every component a sensible pending state:

```tsx
function MetricCard({ label, value }: { label?: string; value?: number }) {
  return (
    <div className="metric-card">
      <span className="label">{label ?? <Skeleton width={80} />}</span>
      <span className="value">{value != null ? value : <Skeleton width={48} />}</span>
    </div>
  );
}
```

**Merge by stable ID, never by position.** As tokens arrive, the same node gets re-emitted with more fields filled in. If you key React children by array index, a node that gains a sibling mid-stream can swap identities and lose its local state. Key by the node's ID so "the amount field arrived for the row I already rendered" is an update, not a remount. This is the same reason `key={index}` is a bug in ordinary React lists — streaming just makes the bug fire constantly.

**Put an error boundary around every node, not just the tree.** Model output is probabilistic. Some fraction of the time a node arrives malformed, or a prop is the wrong type, or the model invents a component you did not register. If one bad node can take down the whole response, your reliability is the product of every node's odds. Wrap each rendered node in its own boundary so a broken chart degrades to an inline error while the table beside it renders fine:

```tsx
function Node({ node }: { node: ElementNode }) {
  const Component = registry[node.type];
  if (!Component) return <UnknownComponent type={node.type} />;
  return (
    <ErrorBoundary fallback={<NodeError type={node.type} />}>
      <Component {...node.props}>
        {node.children?.map((child) => <Node key={child.id} node={child} />)}
      </Component>
    </ErrorBoundary>
  );
}
```

**Constrain what the model can emit.** Progressive rendering is only safe if the set of renderable components is closed. You do not want the model inventing a `<PaymentForm>` you never built. This is where the controlled-vocabulary idea matters: OpenUI defines component libraries with Zod schemas and generates the model's system prompt from that library, so the instructions and the renderer agree on exactly which components and props are legal. The model composes from your registry; it does not author arbitrary code. The error boundary handles the cases where it tries anyway.

## Where OpenUI fits

If you want this without building the parser yourself, OpenUI gives you the pieces:

- `@openuidev/react-lang` — the core runtime: define your component library with Zod, generate the system prompt from it, parse the OpenUI Lang stream, and render it progressively in React.
- `@openuidev/react-headless` — chat state, streaming adapters, and message-format converters if you are wiring this into a conversation loop.
- `@openuidev/react-ui` — prebuilt chat layouts and two ready-made component libraries if you want a working surface before you build your own.

The whole pipeline is: your component library defines what is allowed, the system prompt is generated from it, the model streams OpenUI Lang, and the renderer turns that stream into live React as it arrives. You can scaffold a project to look at the shape of it with:

```bash
npx @openuidev/cli@latest create --name genui-chat-app
```

But the framework is downstream of the idea. The idea is this: if you want generative UI to feel as instant as streaming text felt, the format on the wire has to make a half-finished response a renderable thing instead of a syntax error. JSON can't do that. That is the whole reason a UI-specific language exists.

---

*Token-efficiency figures and the streaming-first design are drawn from the [OpenUI repository](https://github.com/thesysdev/openui). Benchmarks were measured by the OpenUI team with tiktoken on the GPT-5 encoder across seven UI scenarios.*
