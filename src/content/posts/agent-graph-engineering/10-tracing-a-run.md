---
title: "Agent Graph Engineering, Part 10: Tracing a Run, and What It Cost"
description: "A span per graph node with Pydantic AI's model calls nested inside, the span-ordering bug that silently loses every model call, grouping a ticket's runs into its conversation, deciding what a span is allowed to carry before it leaves your machine, and cost as a read over spans you already have."
ogImage: ./_images/cover-10.png
pubDatetime: 2026-12-19T23:00:00+07:00
tags:
  - ai-agents
  - langgraph
  - observability
  - python
series: "Agent Graph Engineering"
seriesOrder: 10
---

> **TL;DR** Wrap every graph node in an OpenTelemetry span and Pydantic AI's model-call spans nest underneath it, so a run reads as the tree of steps it was. One more attribute on the run span groups runs into the conversation they belong to, in order, with its bill. Two details took me the longest. Spans finish innermost-first, so a model call is exported before the span that says which run it belongs to, and an exporter that looks for the parent loses every model call without an error. And a span holds customer text, so what leaves your machine has to be decided on purpose: here everything stays in local files, and a switch strips the bodies on the way to a collector. Cost needs no plumbing after that, because the tokens are already on the spans.

[Part 0](/posts/agent-graph-engineering/before-it-had-a-name/) opened with a complaint about observability tooling, so this post owes an answer.

## Table of contents

## Start with the tool you already have

The first thing anybody reaches for is a platform: LangSmith, Langfuse, Logfire. Drop one in and you get every model call with its prompt, its completion, its tokens and its latency. That is useful and I am not dismissing it.

In the `if/else` systems from Part 0 it was also all I got. When a customer reported that the assistant did something strange, what I wanted was: _this one message arrived, and here is everything that happened to it._ Which step ran first, what it decided, where it routed, what the tool returned, why the reply waited for a human. What I had was fourteen completions in rough time order, and working out which call was which step meant knowing the code well enough to guess. I wrote throwaway scripts to reshape exported traces into something readable more than once.

I blamed the tools for that in Part 0, and that was only half fair. A trace viewer can only nest calls under a structure it is told about, and our flow lived in control flow, so there was nothing to hang the calls on. Give the same tools a declared graph and they do well. LangSmith draws a LangGraph run as a tree of nodes once you set its environment variables. Logfire does the same for Pydantic AI's spans. Langfuse takes OTLP over HTTP and shows the spans as one nested trace. If your team already runs one of them, pointing this stack at it is a reasonable choice, and the export section below is how.

The repo still carries a small trace store of its own, under a thousand lines with the viewer's data shaping and the redaction, for three reasons:

- A fresh clone shows traces with no account and no configuration.
- I decide what goes on a span: what a node decided, where it routed, which conversation the run belongs to.
- Customer text stays on my machine unless I choose to send it somewhere.

The rest of the post is how that store works and what it got wrong along the way.

## One span per node, and the model calls nest under it

The mechanism is small. Pydantic AI instruments itself with OpenTelemetry, and one line at startup turns that on for every agent in the process:

```python
trace.set_tracer_provider(provider)
Agent.instrument_all(True)
```

That has to run before any `Agent` is constructed, which was the import-order note in [Part 9](/posts/agent-graph-engineering/practices-for-both-services/).

LangGraph is different. It has no OpenTelemetry code of its own, and its tracing goes through the LangSmith SDK. That SDK can emit the same runs as OpenTelemetry spans (`LANGSMITH_OTEL_ENABLED`, plus `LANGSMITH_OTEL_ONLY` to send them to your own collector and skip LangSmith's backend), which is worth knowing if you want node spans without writing anything. The repo does not use it, because I want my own attributes on the node span: the run id, where the node routed, and what it decided. So the node span is ours. Every node is wrapped when the graph is built, and no node contains tracing code:

```python
def add_nodes(self, graph):
    for name, node in self.nodes().items():
        graph.add_node(name, traced(name, node))
```

```python
def traced(name: str, node: Node) -> Node:
    async def run(state: Any) -> Any:
        with tracer().start_as_current_span(
            f"node.{name}", attributes={RUN_ATTRIBUTE: state_key(state)}
        ) as span:
            span.set_attribute(STATE_IN, _as_json(state))
            outcome = await node(state)

            written = outcome
            if isinstance(outcome, Command):
                span.set_attribute(GOTO, str(outcome.goto))
                written = outcome.update

            span.set_attribute(STATE_UPDATE, _as_json(written))
            for key, value in _decisions(written).items():
                span.set_attribute(key, value)
            return outcome
    ...
```

A model call made inside `node(state)` happens while the node's span is the current one, so OpenTelemetry makes it a child. Nobody correlates anything. The nodes return `Command`, which was the choice in [Part 4](/posts/agent-graph-engineering/the-agent-and-the-graph/), and it pays off here: the span can record where this run actually went (`graph.goto`), where the diagram can only say where a node may go.

`_decisions` picks the short scalar fields out of what the node returned: a `category`, a `grounded` flag, the class name of a typed output such as `RunTool`. A string longer than sixty characters is treated as prose and skipped. Here is what one run looks like:

![A run's trace: nodes with their decisions, model calls nested inside them, and the resumed frame below](./_images/trace-view.png)

The model calls sit inside the nodes that made them. Each node row says what it decided and where it sent the run, so `support_decide` reads `decision RunTool`, `tool_gate` reads `tool_run pending`, and that is how this run came to stop. The second frame is the same run after a person approved the refund.

A node row with only a duration on it tells you nothing the diagram did not. The decisions are what make the row worth reading, and they are kept short on purpose, for a reason the privacy section comes back to.

## A run is a turn, and a ticket is many of them

`GET /traces/{run_id}` answers what happened to one message. People ask other questions too.

A run that stopped for a person is half a turn. The gate ends the run, the person answers, and the answer starts a new run, which is the design from [Part 7](/posts/agent-graph-engineering/a-run-that-stops-for-a-person/). Those two are filed together with no extra work, because the decision carries the same state back and the run id is in that state. That is the second frame in the picture above.

A ticket is different, because nothing on a span says which conversation it belongs to unless you put it there. So the run's root span carries two ids:

```python
with tracer().start_as_current_span(
    name, attributes={RUN_ATTRIBUTE: run_key, THREAD_ATTRIBUTE: thread}
):
    yield
```

The thread id is a lane, `support:customer:<ticket>`, not the ticket alone. A customer's conversation and the team's conversation about the same ticket are two threads, and reading them interleaved helps nobody.

With that attribute the conversation view is a group-by over spans already collected. `GET /threads/{thread_id}` returns the runs in the order they happened with the conversation's total on top:

![The trace list grouped into two conversations, each turn numbered, with the thread's turns and cost in its header](./_images/conversations.png)

Six runs, two conversations, numbered in order. The per-conversation cost is there because people ask what the conversation cost far more often than what one run cost.

A trace is not a record, though. The store keeps fifty runs in memory and forgets the rest, and the files behind it are a directory with no retention policy. So the backend keeps its own row per run, holding the state the agent handed back, filed under the same run id. Nothing extra goes on the wire for that, because the id is already in the state. The row and the trace describe the same turn, and the one that will still be there next month is the row.

## The bug that silently loses everything

Anyone building the same thing will meet this one, and nothing about it fails loudly.

The store has to file each span under its run. The run id is an attribute I set, so it is on the run span and on every node span. It is not on the spans Pydantic AI creates for a model call, because Pydantic AI has never heard of my run id. The obvious way to handle that: a span with no run id belongs to whatever run its parent belongs to, so look up the parent.

Here is what that version does. A run goes through `support_decide`, which calls the model. The traces page shows the run, shows `support_decide` with its duration, and shows nothing inside it. No model call anywhere, on any run. It looks exactly like Pydantic AI's instrumentation being off, so that is where you look first, and it is fine.

The cause is the order spans are exported in. A span is exported when it ends, and a span tree ends from the inside out: the `chat` span finishes first, then the `invoke_agent` span around it, then the node span, and the run span last. When the model call reaches the exporter, its parent has not been exported yet. The lookup finds nothing and the span is dropped. That is true of every model call, every time, because a model call is always inside something that has not finished.

What every span in the tree does share from the first moment is the trace id. So the exporter keys on that and holds early arrivals until a span shows up that names the run:

```python
if run_id := attributes.get(RUN_ATTRIBUTE):
    self._run_by_trace[trace_id] = str(run_id)

known = self._run_by_trace.get(trace_id)
if known is None:
    self._pending[trace_id].append(record)
    continue

for buffered in self._pending.pop(trace_id, []):
    self._store.add(known, buffered)
self._store.add(known, record)
```

It works like mail arriving for someone who has not moved in yet. The front desk holds it under the apartment number, and hands over the pile when the tenant shows up with a name.

The buffer has a cost of its own. A span tree that never produces a run id, say an agent called outside any graph, sits in `_pending` until the process exits. Everything in this repo runs through a graph, so it does not come up, and it would need a cap if that changed.

## What a span is allowed to carry

Spans feel like logs, and logs feel like a place you can put anything. But look at what is on these:

- Each node span carries the state the node was handed and what it changed, as JSON. That includes the ticket and, after the respond node, the drafted reply.
- Each model-call span carries the prompt and the completion, because Pydantic AI records them.
- Each node span also carries the short decisions from earlier.

All of that is exactly what I want when debugging on my own machine. A trace that cannot show what the model was sent answers very few questions. It is also customer text, and the moment spans are forwarded to a vendor, that text sits in their database, under their retention policy, possibly in another jurisdiction. Nobody signs off on that. It happens because somebody wanted a field visible in a dashboard.

So the repo treats the two destinations differently. The local files keep everything, unredacted. On the export path there is a switch, `ASSISTANT_TRACE_REDACT_EXPORTS`, that replaces the body attributes before a span leaves:

```python
BODY_ATTRIBUTES = frozenset(
    {
        "final_result",
        # A graph state holds the ticket and the draft, so it is a body too.
        "graph.state",
        "graph.state_update",
        "gen_ai.input.messages",
        "gen_ai.output.messages",
        "gen_ai.system_instructions",
        "gen_ai.tool.definitions",
        "model_request_parameters",
        "pydantic_ai.all_messages",
    }
)
```

With it on, the collector still gets the tree, the timings, the models, the token counts and the decisions. That last one is why `_decisions` skips anything long. The decisions are the attributes that survive redaction, so they must never contain prose, and a test pins it:

```python
def test_prose_is_skipped_by_length(self) -> None:
    draft = "Thank you for reaching out. " * 10
    recorded = _decisions({"answer": draft, "approved": True})

    assert "answer" not in recorded
    assert recorded == {"approved": True}
```

Skipping by length instead of by a list of field names means a new field is safe by default. Somebody adds `summary` to a node's output next month, and it stays out of the surviving attributes without anyone remembering to exclude it.

Two limits, stated plainly. The switch is off by default, because a dashboard that says `[redacted]` everywhere is not worth having. That means turning it on when the collector belongs to someone else is on you. And the blocklist is a list of attribute names. If a Pydantic AI upgrade starts recording bodies under a new key, that key goes out until someone adds it, so the list is worth a look on every upgrade.

## Cost is a read over the spans

I expected cost tracking to be plumbing: counters threaded through agents, or a middleware. It turned out to need neither. Pydantic AI stamps every model-call span with the provider, the model and the token counts, so the cost of a run is a sum over spans the store already holds:

```python
def cost(self, run_id: str) -> RunCost:
    total = RunCost()
    for span in self.spans(run_id):
        if (call := cost_of_span(span.attributes)) is not None:
            total = total + call
    return total
```

`cost_of_span` looks the price up in `genai-prices`. Pydantic AI will also put a cost on the span itself when it knows the price. I do the fold in the store anyway, because of the case where nobody knows the price: the scripted model the repo runs on with no API key, or a provider the price table has not seen. Those calls still report their tokens, and the total carries a `priced` flag and the names of the models it could not price. An unpriced run shows as "0.00, unpriced".

Without the flag it would show as $0.00, and a zero that means "free" looks identical to a zero that means "I do not know". Someone will eventually compare two models on that number.

## Routing models, and the config split that makes it safe

Cost only matters if you can act on it, and the lever is which model runs which step. Two decisions usually get tangled there, and the repo keeps them apart.

The **purpose** a step runs under is system config. There are two: `DECISION` for classification and routing, which should be cheap and fast, and `ANSWER` for customer-facing prose, which should be the strong model. A node names a purpose and never a model, so classification cannot end up on the expensive model because one step forgot.

The **model** filling a purpose is user config. Moving the decision slot from OpenAI to Anthropic changes no graph code, because no graph code ever mentioned a model.

The product exposes it the same way, as a purpose with a model slotted into it:

![A settings panel assigning a model to the decision purpose](./_images/model-purpose.png)

One small story from that enum. It had a third member, `vision`, for a while. It was configurable, priced, and offered to users in that settings panel, and nothing in any graph ran under it. A user could change it, see the change saved, and reasonably expect something to happen. I removed it, and it comes back in the same commit as the graph that reads an attachment.

## The store ships with the agent

The trace store always runs. It is not one of the export choices:

```python
class TraceExport(StrEnum):
    OFF = "off"
    LOCAL = "local"
    OTLP = "otlp"
    BOTH = "both"
```

`ASSISTANT_TRACE_EXPORT` only decides where spans go after the in-memory store has them: nowhere, files on disk (the default), an OTLP collector, or both. Asking to forward with no endpoint configured is refused at startup. The alternative is an agent that starts cleanly and sends nothing, which looks exactly like a collector that is not receiving, and you would find out during an incident.

I want to be precise about what is proven on the export side, because it is easy to overclaim an integration. The repo tests it against a fake collector: a real HTTP server that checks spans leave the process, hit `/v1/traces`, carry the auth header, and have a protobuf body. Langfuse, Jaeger and Grafana are all an OTLP endpoint plus a header, so one fake collector covers the path for all of them. A fake collector does not prove any vendor's ingestion, so I also ran it against Langfuse Cloud by hand. With `ASSISTANT_TRACE_EXPORT=both`, one run arrived as one trace. The node spans nested the way they do locally, each model call showed up as a generation under the node that made it, and Langfuse's own cost for the run matched the store's, $0.0045 on both sides. Two things to expect: the trace took a few minutes to become readable, and with redaction off the ticket text went along with it, as the last section said it would. Jaeger and Grafana I have not tried.

Two things follow from the store being built in. Someone who clones the repo gets working traces immediately, which matters for a reference you are evaluating. And at 2am, the person who needs to know what a run did is not blocked on a third party being reachable, or on remembering whose account the trace went to.

There are two viewers in the console. `/traces` renders a run as the chain of steps it was, and `/graphs` renders the graph itself from the compiled code, so the architecture diagram cannot go stale. That was the other complaint in [Part 0](/posts/agent-graph-engineering/before-it-had-a-name/).

## What it costs

**Spans are not free.** Every node opens one, every model call adds more, and each node span serializes the state it was handed. Next to model latency that is noise. On a hot path with a large state it would not be.

**The in-memory store is bounded** at fifty runs, and then it forgets. The files behind it are what make an older trace readable.

**Local trace files grow and nothing prunes them.** They are the reason a trace survives a restart, and in the container setup they sit on a volume. The next step is object storage, where retention becomes a lifecycle rule on the bucket. Two things to settle before moving: S3 has no append, so a line per span as it finishes does not port and you end up uploading once at run end, and the key layout decides whether "delete everything about this customer" is a list or a full scan.

**Redaction is opt-in and name-based.** Both limits are in the privacy section and both are yours to watch.

**You are maintaining a trace viewer.** A small one, and still code that a vendor would otherwise own.

**A trace tells you what happened and has no opinion on whether it was right.** A perfectly traced run can be a confidently wrong answer. The span records that the model said something. It cannot tell you whether it should have, and that is the next post.

Next up is testing and evals: mocking the model at the HTTP layer, running the whole system with no API key at all, and the eval suite that lets you change a model without crossing your fingers. Hope this one is useful, and if you build one thing from it, make the exporter key on trace id.

I write these deep-dives and maintain a handful of Python libraries, so if that is your kind of thing, follow along on [GitHub](https://github.com/huynguyengl99) and [LinkedIn](https://www.linkedin.com/in/huynguyengl99/).
