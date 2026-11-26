# Finding the bounded contexts by event storming

This document says how a product is cut into bounded contexts, how a single wish is checked against
that cut, and how a running code base is moved onto a new cut one context at a time. The patterns a
cut uses — integration events, Published Language, Conformist, the shared kernel — are described in
[Strategic Architecture](../architecture/strategic-design.md) and
[Integration Patterns](../architecture/integration-patterns.md). This document says where the
boundaries go.

## The criterion for a context

A cut is right when every context passes one test.

**A context lives on its own from its interface to its storage.** It has its own UI or API, its own
use cases, its own model and its own repositories. Nothing of another context is needed to run it,
apart from what reaches it as events.

**Dependencies between contexts are asynchronous and few.** A context hands over through integration
events. Each event carries the values its receiver needs, never a reference the receiver would have
to follow back. So each context could run on a system of its own.

**Synchronous only as a read-only Conformist on a published model that changes seldom.** A context
may read another's Published Language — a product description, a glossary, a configuration, a
catalog of rules — as long as it changes nothing in it and the model changes seldom and reads the
same everywhere. A context never asks another synchronously for an answer or for state that changes
often. Such a call couples the two at runtime: one is down, both are down; one changes its model,
both are deployed.

Reading the event stream is how a context receives events, not a read of another's model.

**Each context serves its own view; a view embeds another's part read-only.** The rule above is about a
context's flow — what it needs to decide and go on. A screen is something else: it only shows. Each
context serves its own view, and where that view shows another context's data, it embeds that
context's part — a fragment, a read-only query of its api — as micro frontends do. Data a view only
shows is never replicated into a context for the view's sake; events carry only what a context's own
flow needs. No view decides anything, and a part whose context does not answer stays empty instead of
taking the view down.

If a context fails the test, the cut is wrong, not the test. Two places a cut usually breaks:

- **A synchronous write into another context.** Ordering writes the order's status into Shipping's
  table. Either the status belongs to one of them and the other learns of it through an event, or
  the two are one context.
- **A synchronous question about live state.** Ordering asks Inventory "is it in stock?" during
  checkout. Either Ordering keeps its own read model fed by Inventory's events, or reservation is a
  step of a process both take part in, through events.

## Event storming by agents, blind

Event storming finds the cut from behaviour, not from code. With agents, it runs as several passes,
each in a fresh context of its own, each writing one file:

| Pass | Reads | Writes |
|---|---|---|
| Events | the product description, the epics, the code | a timeline of domain events, in the past tense |
| Commands | the same | who triggers what: actors, commands, the policies "whenever … then …" |
| Aggregates | the same | what is written consistently in one step, the read models, the hotspots |
| Masterplan | the plan and the epics only | the events and boundaries the plan intends |
| **Blind** | behaviour only: the product description, the epics' intent and journey, the stories' Given/When/Then | the timeline, the aggregates and the boundaries — from nothing else |

**The blind pass reads no domain map, no context fields and no code.** A domain map that exists is
read as the answer, and the pass confirms it. A context field on each story is the old cut written
down a second time. Code that is not finished shows how it is built today, not where its boundaries
belong. The blind pass is the one that can disagree; the others find the detail.

A pass that reads the existing map confirms it. That is no evidence for the map. Only the blind pass
counts as evidence for a boundary.

### The synthesis

The passes are compared in one more step:

- **Seams appear where few events cross.** A cluster of aggregates and events that talk among
  themselves and send few events out is a context.
- **Pivotal events mark a boundary.** Where the language changes and someone else takes over, the
  event that crosses is a hand-over point. An event that stays in one sequence of steps is no
  boundary, however important it is.
- **Where the passes disagree, the criterion decides.** The blind pass may split what the criterion
  keeps together: three steps of one process, synchronous among themselves, are one context.
- **The same word in two meanings is a boundary.** "Order" as a cart being filled and "order" as a
  shipment being packed are two contexts, each with its own glossary.

The customer journey checks the result. It is walked once across the contexts, from the first
contact to the last, and each step is named by the event that hands it over. A step that needs a
synchronous call outside the rule above, or a file another context writes, shows the cut is not yet
right.

A command name in the client is a hint, not a cut. A verb of a command line or a menu often shows a
feature, sometimes a context.

### Hand-over points are integration events

Every hand-over the synthesis found becomes an integration event (`…Event`), a published contract
mapped from the domain event at the boundary. Domain events stay inside their context.

- **A domain event is thin**: the aggregate's id and what changed. A listener in the same context
  loads the rest through its repository.
- **An integration event is fat**: it carries every value its receiver needs. The mapper at the
  boundary builds it from the domain event and what it loads.

Both land in an outbox; another context reads only integration events. The mechanics are in
[Optional events and reliable delivery](../architecture/integration-patterns.md#optional-events-and-reliable-delivery)
and [Reacting to an event](../architecture/integration-patterns.md#reacting-to-an-event).

## Three levels, by what a wish sets off

Event storming is not run for every wish. It scales with what the wish touches.

| Level | The wish | What runs | Who decides |
|---|---|---|---|
| 1 | stays within the map | a light check: which context, which terms and operations of its glossary, which events — and whether one of them leaves the context | nobody; the story is written as usual |
| 2 | does not fit the map: a new context, a new relationship, an event handed to another context | a targeted event storming over the wish's slice only; the story is not written yet | the person: a new context or a widened one, the integration events as hand-over points, the change to the domain map |
| 3 | a rebuild or a new product | the full event storming: all passes, the blind one included, the synthesis, an in-between epic to move the code | the person, started on purpose — never from a wish |

A product that is one context, built as an app of its own, pays nothing. Its domain map names one
context; level 1 is trivial, and level 2 only fires where a wish truly leaves it. How many contexts a
product has stays the person's decision, never the tool's.

## Moving a running code base one context at a time

A new cut on a code base that runs is not a rewrite. The code moves into its contexts piece by piece,
and the product keeps working after every piece. Four lessons hold for it.

**Boundary decisions come first, as tasks of their own.** Moving a context runs into questions the
move cannot answer: who writes a record that two contexts write today, where a reading lives, whether
a test that pins old behaviour may change. Each is a real design decision. Asked one by one, in the
middle of a move, each stops the work. So they are found before the move — by a reader that has the
code in front of it — and answered in one sitting. Each answer becomes a task that runs before the
move:

- **One writer per file and per model.** Where two contexts write the same record, one becomes its
  owner and the other publishes an event the owner applies.
- **Reads go onto events before the move.** Where a context reads another's live state, it gets its
  own read model fed by events first. Then the move changes no behaviour.

**A move is a task, and its tests move with their code.** A move that changes no behaviour carries no
new acceptance criteria; the whole suite is its evidence. The tests move with the code they test:
their behaviour and assertions stay, their imports and module may change. A rule "a test stays as it
is" means the behaviour, not the bytes of the file.

**A hand-over made visible is the one criterion.** A story that moves code and claims criteria finds
them green before it starts. What is new is a hand-over that was a write into another context and
is now an event on the stream. That event is the criterion, and nothing else.

**The architecture suite reads one module per layer and per context.** When each context has its own
module per layer — domain, application, adapters — the rule suite sees the boundary in the module
graph. A raw import across contexts then fails the build, and two names for the same context are
refused. The cut stays honest while it is being made.

## Related

- [Strategic Architecture](../architecture/strategic-design.md) — bounded contexts and the shared kernel
- [Integration Patterns](../architecture/integration-patterns.md) — events, Open Host Service, Conformist reads
- [Delivering a story](./factory.md) — the backlog contract a wish becomes a story in
