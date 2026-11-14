# Test Levels in Domain-Centric Architecture

This document defines the three test levels a story's scenarios are tested at, which scenario goes to which
level, how a test at any level is written so that its result means something, and the three kinds of
end-to-end test that are easy to mix up.

---

## Table of Contents

- [The three levels](#the-three-levels)
- [The happy path end to end, the rest integrated](#the-happy-path-end-to-end-the-rest-integrated)
- [The use case once, each adapter its translation](#the-use-case-once-each-adapter-its-translation)
- [Every invariant a unit test, every guard an invariant](#every-invariant-a-unit-test-every-guard-an-invariant)
- [Integrated, not integrated against another system](#integrated-not-integrated-against-another-system)
- [A test that holds](#a-test-that-holds)
- [Smoke test, happy-path test, journey test](#smoke-test-happy-path-test-journey-test)
- [Test shapes](#test-shapes)
- [Related Documentation](#related-documentation)

---

## The three levels

| Level | What it runs | What it proves |
|---|---|---|
| **unit** | one aggregate, entity, value object or domain service, no framework | an invariant the domain must never break, its guards included |
| **integration** | a use case through its input port in the wired application, with real outgoing adapters and persistence as the project runs it in tests, an external system stubbed at the protocol — or an incoming adapter's translation against a stubbed input port | a scenario's business outcome and every outgoing adapter the use case passes through — or what an incoming adapter makes of a request and of a result |
| **e2e** | the running application through its page, in a browser | that the page is wired to the use case, and what only a browser can observe |

**Rule: a scenario is tested at the lowest level that observes its `Then` from outside.**

The integration level has two shapes, set out [below](#the-use-case-once-each-adapter-its-translation): the
**port test** of a use case and the **adapter test** of an incoming adapter. Where a test records its level in one
word, it writes `unit`, `port`, `adapter` or `e2e`.

The layering makes the integration level strong. The domain is free of framework types, adapters translate at
the edge, a use case sits behind an input port. A scenario whose `Then` is a business outcome or a response is
fully observable below the page, through the same adapters a browser test would pass. What is left to a browser
is what the page does after it has loaded: a countdown, a script's reaction to a click, a notification.

**Rule: the end-to-end suite starts the application itself, on a free port.** A suite that drives an
application someone started beforehand tests whatever happens to answer on that address: another service on
the port turns every test red, a missing one skips them all, and neither says anything about the page. A suite
that starts its own application brings what it needs — an external system as a stub it starts first, the
database the application's tests already use — and runs the same on a laptop, in CI and in a pipeline's gate.
The same tests may still be pointed at a deployment by naming its address; that is a check of the deployment,
not the suite's normal run.

## The happy path end to end, the rest integrated

**Rule: one scenario per story is the happy path. It gets the e2e test; every other scenario is integrated.**

The happy path is the scenario that shows what the story is for, as its author would demonstrate it. It is
marked where the story is written (`#### <key> (happy path)`), not picked later by whoever plans the tests: the
person who knows what the story is for is there when it is written, and two plans cannot pick differently.

One e2e test per story covers the page's wiring once. A browser test per scenario tests the same wiring again,
runs slower and fails for reasons that have nothing to do with the scenario. In a delivery pipeline the cost is
higher still: every mapped test runs several times — red before the build, green after it, once more before
the commit — and a flaky test makes the gate itself non-deterministic.

A scenario whose `Then` only a browser can observe is the exception, and the plan says why
(`browser-only: <why>`). A pipeline gate can check the rule: an end-user test for any other scenario is
refused.

An adapter's translation in all its cases — a refusal from the provider, a timeout, a malformed body — is
reached by the integration tests of the scenarios that name those cases. A case the adapter handles and no
scenario names is not a criterion; it gets an integration test of its own, beside the unit tests for the
invariants.

## The use case once, each adapter its translation

**Rule: a use case is tested once, through its input port. An incoming adapter is tested for its translation.**

A use case is often called from more than one place: a page, an API, a message consumer, a tool an agent calls.
A scenario tested through each of them tests the same use case once per adapter — the same outcome, the same
persistence, the same stubs — and every one of those tests breaks when the use case changes. So the level has two
shapes:

- **The port test** runs the use case through its input port in the wired application: real outgoing adapters,
  persistence as the project runs it in tests, an external system stubbed at the protocol. It asserts the
  scenario's business outcome — what is stored, refused, published, returned. It is the test of the use case,
  whichever adapter calls it.
- **The adapter test** runs one incoming adapter against a stubbed input port: the request it turns into a
  command, and the page, status or payload it makes of the result and of each refusal. It asserts what only the
  adapter produces — a text on the page, a status code, a redirect, a message's payload. Where the framework
  offers a slice for the adapter alone (a web slice in Spring, a test host in ASP.NET Core), it runs in that.

A scenario's test is the one whose shape observes its `Then`: a business outcome goes to the port test, a text or
status only the page or the API shows goes to that adapter's test, with the stubbed port answering the outcome.
The happy path's end-to-end test is what proves the two fit together.

**Rule: a scenario gets an adapter test only where the adapter itself produces what its `Then` says.** A quoted
text, a status, a redirect, a mark on the page — these exist only in the adapter, and only an adapter test
observes them below the browser. A value the use case computes — a trimmed title, a count, a sorted list — is
proven by the port test; the page merely shows it. An adapter test for such a value has nothing left to prove: its
stub returns the computed value, so the test either repeats the port test's claim without proving it, or claims a
computation it never ran, whatever its name. Such a scenario gets the port test alone.

A refusal the page shows needs both: the port test proves the use case refuses, and with which refusal; the adapter
test proves the text, its stub answering with that same refusal. Where the context returns its refusals, the port
test asserts the case the use case returns, with its values, and the adapter's stub returns the case, never throws
it. The two tests meet at the result type, and the compiler holds the seam: a renamed case, or a new one, breaks the
adapter's switch before any test runs. Where the context throws its refusals, the failure type is the seam: the stub
throws the very type the port test asserts — never a parent, never a generic one — so a use case that starts to
throw another turns the port test red instead of leaving the page answering a refusal that no longer comes.

Stubbing the input port in an adapter test is not the mistake the next section warns about: there the adapter
under test is replaced by a stub of its own port; here the adapter is the unit under test, and the use case behind
the port has a test of its own.

The outgoing side has no second shape, because the reason for it is missing: an output port usually has one adapter
in production, so the port test that runs it proves the use case and that adapter's translation in one pass. A
mocked output port would prove the mock, and the adapter would need a test of its own anyway. Where a port does have
several adapters — two payment providers, a cache in front of a store — the port test runs one, and every adapter
gets a **contract test**: one test of what the port promises, run against each adapter.

## Every invariant a unit test, every guard an invariant

**Rule: every rule a domain type enforces is an invariant, and every invariant has a unit test. A guard nobody
named as an invariant is not written.**

An invariant is what the domain must never let happen, whatever calls it: a title that is empty or longer than
allowed, a task completed twice, an order line with a negative quantity. It belongs to the aggregate, entity or
value object that holds the data, and it is tested there, without a framework — the part of the suite that
survives a rewrite of every adapter.

The guards a type's constructor carries are invariants too: a value that is required, trimmed, within a range,
unique within its aggregate. A criterion rarely names them, because a user never reaches them through the page —
the page trims, the form requires. That is exactly why they need their own test: the next caller is not the page.
A guard written without a test is code nobody asked for; one that is needed is named as an invariant and tested
first. Planning names the invariants of every domain type a change touches, its guards included, or says why a
type has none.

## Integrated, not integrated against another system

**Rule: an external system is stubbed at the protocol, never mocked at the port and never called for real.**

An integration test of an outgoing adapter runs the adapter against a real HTTP server on a free port that
answers what the test arranges (WireMock in Java, WireMock.Net in .NET). The adapter builds its request and
reads the status and body exactly as it does in production, so the test proves the translation.

Two alternatives look similar and prove less:

- **A mock of the port** replaces the adapter itself. The test then covers everything except the one thing the
  change is about — the translation. When a story changes an adapter, mocking its port is a defect in the test.
- **A shared or real instance** of the other system makes the test pass or fail on that system's state and
  availability. Spotify calls this an *integrated test*: "a test that will pass or fail based on the correctness
  of another system". It belongs in a staging check, not in the suite a change must pass.

## A test that holds

**Rule: a test proves one behaviour, from preconditions it builds itself, and it can turn red.**

The levels say where a test runs. This section says how a test is written so that its result means something:
green when the behaviour is there, red when it is not, whatever ran before it. The rules hold at every level. The
names come from Gerard Meszaros, *xUnit Test Patterns* (2007); the properties from Robert C. Martin's F.I.R.S.T.
(fast, independent, repeatable, self-validating, timely) and Kent Beck's *Test Desiderata*.

### A fresh fixture, at every level

**Rule: a test creates what it needs, with values of its own, and reads no data another test can change.**

Meszaros calls the state a test runs against its *fixture*. A **Fresh Fixture** is built by the test itself; a
**Shared Fixture** is built once and read by many tests. A shared fixture saves setup and costs independence: one
test changes a record, and another fails later, in another order, without a reason it can show. Meszaros names
that smell **Interacting Tests**. It shows up as "expected 2 rows, got 4", only on the build server, only when the
tests run in parallel.

So a test gives its data values of its own — a title made from the test's name and a random part, a user of its
own — and asserts only about that data. Emptying the store before each test is allowed. Unique data is better,
because the tests can then run in parallel and against a store that is not empty. A test passes alone, first,
last, repeated and in parallel.

Seed data is a shared fixture too. A test that changes a seeded record, or needs one of its values to be exact,
creates its own record instead and reads only that one.

### The fixture is visible and minimal

**Rule: the preconditions a test depends on stand in the test, and the fixture holds no more than the behaviour
needs.**

A test whose outcome depends on a seed file, on a row someone inserted once or on a builder default its reader
cannot see has a **Mystery Guest** (Meszaros): to understand why it is green, the reader has to look somewhere
else. A **Minimal Fixture** holds what this one behaviour needs. A general fixture shared by tests that need
different parts of it makes every one of them depend on all of it.

Builders and helpers are welcome, under one condition: DAMP over DRY (*Software Engineering at Google*, 2020,
ch. 12). A builder gives defaults; the test states the values its outcome depends on.
`aTask().titled("Write report").completed()` before an assertion on "Write report" can be read in one place;
`aCompletedTask()` with the title hidden in the builder cannot.

### One behaviour, named after what it proves

**Rule: a test proves one behaviour, and its name says which. A test that stays green with the action deleted does
not name the action.**

One behaviour per test means one reason to fail: the name of a red test says what broke. The name describes what a
user or a caller observes — `refusesAnEmptyTitle`, `showsTwoOfThreeTasksOpen` — never the method under test and
never an id from the backlog.

The name is a claim, and the test has to keep it. An adapter test runs against a stubbed input port, and the
stub's answer is the test's own arrangement. Such a test cannot prove the change that led to the answer, so it is
named after the state it shows (`showsTwoOfThreeTasksOpen`), not after the change
(`showsOneOpenTaskLessAfterCompletingOne`). The change belongs to the port test, which runs the real use case. A
value the use case computes — trimmed, counted, sorted — gets no adapter test at all
([above](#the-use-case-once-each-adapter-its-translation)).

### A test can turn red

**Rule: a test is seen red before it is trusted. A test that asserts its own stub back proves nothing.**

A new test fails first, on its assertion — not on a missing class or a wiring error — and turns green when the
behaviour is built. A test that is green before the behaviour exists is green whatever the code does. The usual
causes are a stub that already returns the expected answer, an assertion inside a condition nothing meets, an
absence checked before the page has reacted, and an assertion on a mechanism the code does not use. For each
assertion, ask: with the behaviour absent, would it turn red?

Where the behaviour exists already, the test cannot be seen red first. Change the production code minimally so
that the behaviour is gone, watch the test turn red, and revert the change. That is mutation testing, done by hand
for one rule.

### No logic in a test

**Rule: a test reads top to bottom — no loop, no condition, no expected value built from parts.**

Logic in a test needs a test of its own (*Software Engineering at Google*, ch. 12). A loop over cases hides which
case failed. A condition skips its assertion when nothing meets it. An expected value built by the same
concatenation as the code repeats the code's mistake. Cases that can fail apart are tests of their own, and an
expected value is a literal or the very value the test put in.

The rule is about the expected value, not about the fixture. A helper call that makes a title unique belongs to the
fixture: the test keeps the value in a variable and asserts against that variable, never against a string rebuilt
from its parts.

### State over interaction

**Rule: a test asserts the outcome. It asserts an interaction only where the interaction is the outcome — a message
to a system the application does not own, an event published, the call an incoming adapter makes on its port. What
a stub returns is never the result a test asserts.**

This is the classical side of the debate Martin Fowler describes in *Mocks Aren't Stubs* (2004). Collaborators the
application owns are real in tests; only what it does not own is replaced, at its boundary (Vladimir Khorikov,
*When to Mock*, 2020). A test that verifies the code called `save` proves the call, not that anything was stored.
It breaks when the code is restructured and stays green when the stored value is wrong. The levels above follow
from the same choice: real outgoing adapters and the project's own database, an external system stubbed at the
protocol.

An adapter test stubs its input port and asserts what the adapter makes of the stub's answer, never the answer
itself. The adapter's translation goes both ways, and both are its outcome: the command it hands to the port for a
request, and — for input that does not parse — that it does not call the use case at all. Asserting that command,
or that the port was not called, is asserting the adapter. Asserting a value the stub was arranged to return is
asserting the stub.

### Time and randomness are injected

**Rule: the code under test reaches the time and chance only through what is injected. A test fixes the clock and
seeds the source.**

A test that reads the real clock passes in the morning and fails at midnight. One that draws from an unseeded
source fails once in a thousand runs. Domain and application code take a clock (`Clock` in Java, `TimeProvider` in
.NET) and a random source as dependencies and never call `now()` themselves; the test hands in a fixed clock and a
seeded source. In the browser the page's clock is faked and paused ([E2E Testing](e2e-testing.md#time-and-permissions-belong-to-the-test)).

### No fixed sleep

**Rule: a test waits for a condition, polling with a timeout — never for a fixed time.**

A sleep is too short on a loaded machine and too long everywhere else. A test waits for the state the action leads
to — the element, the row, the message — with a timeout that fails the test when the state never comes.

### A flaky test is fixed at once

**Rule: a test that fails without a change is fixed the day it is seen, never retried into green.**

A suite with even a small share of flaky tests stops being read: a red run is rerun instead of looked at
(*Software Engineering at Google*, ch. 11). An automatic retry hides the cause and keeps the cost. The causes are
usually the ones above: a shared fixture, the real clock, a sleep, a locator tied to the markup around an element.

### Select by a stable marker, never by position

**Rule: a test that reads a page locates an element by a stable marker of its own, never by its position among
siblings.**

`//*[@data-test='task-title'][2]` means the second title within one parent. When a later change gives each task an
entry of its own, every title is the first in its parent; the locator finds nothing, although the page is right. A
locator that breaks when the markup around the element changes is a test that changes without a change in
behaviour. Beck's *Test Desiderata* call the property it lacks *structure-insensitive*. The rule holds for an
adapter test that reads the rendered page as much as for a browser test; [E2E Testing](e2e-testing.md#a-marker-not-a-position)
shows the locator that replaces it.

## Smoke test, happy-path test, journey test

All three drive the running application end to end. They answer different questions and belong to different
places.

| | Smoke test | Happy-path e2e test | Journey test |
|---|---|---|---|
| question | does the system run at all? | does this story do what it promises? | does the critical flow still work? |
| scope | broad and shallow: the application starts, a page or endpoint answers | one flow, the story's own surface | one flow across stories and contexts, to the epic's outcome |
| assertions | barely more than "no error, page there" | the scenario's `Then` | the business outcome — the epic's outcome event |
| belongs to | the setup of the project and of each test runner | a story, as a criterion | an epic, as a guard |
| proof that it works | broken once on purpose at setup | red before the build | none — when it can be written, every step exists |
| runs | after the setup, and whenever the runner changes | with the story's tests | in CI |

**A journey is defined by an epic, not by the product description.** An epic states an intent and names its
outcome event — the fact at the end of the flow. Its journey is that flow, walked end to end until the outcome
event is published, and it can only be written once the stories that build its steps are delivered. Before the
first line of code nobody can say which flow that will be. Once its stories are delivered, an epic without a
journey is unguarded until it names one or decides against one, with a reason.

A journey test is a regression guard. It is green when it is written, which a criterion may never be, so it is
not a story's criterion but an item of its own that depends on the stories it walks. A journey run against a
deployed environment with synthetic data works as a post-deploy check; that is operations, not development.

## Test shapes

The pyramid (Cohn, Fowler) asks for many unit tests and few UI tests; the trophy (Kent C. Dodds) for mostly
integration tests; the honeycomb (Spotify) for integration tests at the service boundary and no integrated
tests against other systems. Martin Fowler points out that much of the debate is vocabulary: what one team
calls a sociable unit test, another calls an integration test. The levels above use the words in the sense of
the table at the top.

A recent position starts with end-to-end tests, because agents make them cheap to write. That is an argument
about writing tests. In a pipeline that runs every test several times per story, the cost is in running them,
and the part that carries over is "cover the critical path end to end" — the happy path per story, the journey
per epic.

## Related Documentation

- [E2E Testing](e2e-testing.md) — the craft of the browser test itself: data-test attributes, Page Objects
- [ArchUnit Governance](archunit-governance.md) — the architecture tests, a level of their own beside these three
