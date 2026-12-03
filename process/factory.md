# Delivering a story: backlog, stages, gates

Domain-Centric Architecture says how an application is shaped. This document says how one piece of
behaviour gets built in it when an AI agent does most of the typing — and how anyone can tell,
afterwards, whether it was really built.

The rule the whole process rests on: **what enforces the process must not live in the tool.** An
agent that judges its own work reports success; a check that lives in one editor's configuration
does not exist for the next person. So the process is carried by two things only — files in the
repository, and commands the build can run. Which agent, editor or model executes it is then a
detail that may change without the process changing.

## Table of Contents

- [Three parts](#three-parts)
- [A foundation, an inflow, the cycle](#a-foundation-an-inflow-the-cycle)
- [The project description](#the-project-description)
- [The backlog contract](#the-backlog-contract)
- [The living spec: stories are changes](#the-living-spec-stories-are-changes)
- [Ideation: which problem is worth solving](#ideation-which-problem-is-worth-solving)
- [Outcome events](#outcome-events)
- [The stages and their hand-over files](#the-stages-and-their-hand-over-files)
- [Gates](#gates)
- [What the project declares](#what-the-project-declares)
- [Escalation: the three answers a run may not give itself](#escalation-the-three-answers-a-run-may-not-give-itself)
- [Journeys: a guard over what is delivered](#journeys-a-guard-over-what-is-delivered)
- [Tasks: what keeps behaviour](#tasks-what-keeps-behaviour)
- [Acceptance: a human looks before it counts](#acceptance-a-human-looks-before-it-counts)
- [Lessons: what repeats is counted, a person places the correction](#lessons-what-repeats-is-counted-a-person-places-the-correction)
- [Without a session: requests](#without-a-session-requests)
- [Several factories on one backlog](#several-factories-on-one-backlog)
- [Building one: what actually holds](#building-one-what-actually-holds)
- [Starting where you are](#starting-where-you-are)

## Three parts

A factory that delivers stories has three parts, and each lives in its own place:

- a **project description** — what is to be built, written by people before the code;
- a **backlog** of epics and stories, written by people, each story small enough for one run;
- a **runner** that works the backlog off, stage by stage, with a check between the stages.

```text
dca-factory.profile.yaml   the stack profile — the person's, committed
dca.profile.yaml           the method's configuration: where things are, the resolved conventions — optional
product/                   what is to be built and what holds (people write it; the spec is kept by delivery)
  overview.md              what, for whom, surfaces, qualities, what it is not
  tech.md                  stack, frontend approach, persistence, runtime, integrations, version policy
  domain.md                the designed cut: contexts, subdomain types, relationships and why
  spec/                    what holds: per context its scenarios and its glossary, the shared kernel's glossary, the journeys
  epics/<epic>/            the changes: the epic, its stories, and beside each story its decisions
  discovery/<topic>/       research and proposed epics
.agents/factory/           the installed pipeline (checks, runner) — replaced whole by an update
.dca-factory/runs/<story>/ the run's protocol: hand-overs, marks, journal — disposable
docs/                      what exists and why — written after the code, some of it generated
```

One owner per place. `product/` is the people's — the description, the epics with their stories and,
beside each story, the questions a stage asked and the answers a person gave. `.agents/factory/` is
installed code, `dca-factory.profile.yaml` the person's configuration, `.dca-factory/` the run's
protocol. A story carries its own state: `status: draft | approved | adopted | superseded` is the
person's line; `status: delivered`, `delivered:` and `delivered_by:` say that it is delivered, when, and
who claims it — `gate` where the last gate wrote them, `hand:<who>` where a person built the story and
delivered it by hand. Built or adopted makes no difference once delivered: one end state. A hand's claim
is a claim until the factory checks it the way it checks adopted behaviour; then the gate's line replaces
it. So the run folder can be deleted at any time and the factory still knows what is delivered and what
was decided; what is lost is history — hand-overs, the journal, what a story cost. Which stories are
delivered, and by whom, needs no tool: the front matter says it, and a `grep` lists it.

`product/` holds **intent** and **what holds**: written before the code, and read by every stage as input. `docs/` holds
**what exists and why** — architecture documentation, decision records, maps generated from the
code, user and operations guides — written after the code, by people and by the stage that documents
a story, which writes only what the code confirms. The rule of thumb: an intention that need not be
built yet goes to `product/`; a statement the code could show goes to `docs/`. A context's glossary
belongs to its spec — the language of what holds — not to the code's folders, and not to the designed domain. Where the two places meet — the designed map against a map generated from
the code — a difference is a finding, not a duplicate: a context planned and not built yet, or built
without having been designed.

Setting the factory up is one step that does only what is missing, in any order relative to the
code: the description before the code, the code before the description, or an existing project that
has both and gets the factory added. A second run finds everything in place and writes nothing.

## A foundation, an inflow, the cycle

A person meets the factory in three parts. The **foundation** is written once and changed when the product or
the stack moves: setting the factory up, and describing the project. The **inflow** fills the backlog when there
is new work to find. The **cycle** is what every story turns through, one turn per story:

```text
foundation   set up · describe                              once, and when something moves
inflow       discover — beside it a wish, a judge's finding, an epic's journey     when there is new work
cycle        backlog → run → decide → delivered             with every story
                      └ plan → test → build → tidy → judge → document
```

- **Discover** finds the problem worth solving and proposes epics, each with its outcome event. It is one way
  into the backlog, not a step every story passes: a person who knows the epic writes it straight away, a wish
  becomes a story in a person's words, a judge's finding taken to the backlog becomes one, and a delivered epic
  without a journey test proposes its journey. A discovery's own questions are answered where it is read.
- **Backlog** turns a released proposal, or a person's words, into an epic and its stories, and releases them.
- **Run** takes a released story through the six stages. The stages are the inside of this one step, and only
  of this one.
- **Decide** answers what a stage of a story may not decide alone, and accepts what a person looked at.
- **Delivered** shows what is done: stories, epics and their outcome events. Delivered is not shipped — the
  factory delivers stories into the repository, a release is the project's own step.

Above the cycle runs a slower loop that is no step of its own. An epic names its outcome event; a discovery
proposes the epic with it. Delivered shows whether the event happens — the epic's journey ends in it —, and an
event that does not happen can start the next discovery.

Beside the three parts stands the **rulebook**: what the gate checks, what the runner decides, what each stage is
told. A person looks it up; no story passes through it.

Describe stays out of the cycle because the description is not rewritten per story. It is amended in parts,
each by the step that found the reason: a structural answer brings the designed map and the product's
surfaces in line, the document stage the glossary and the map, a discovery may propose a description change
that a person releases, and a new technical capability adds its line to the stack. Each of these goes
through the description skill or the step that owns the part, never through a build stage.

Every step of the inflow and the cycle leaves its state in files and answers a command — `status`, `decisions`, `discover
--list`, also as JSON. So any tool may draw them; none has to. Every order a view shows is the factory's
too — what comes next in the schedule's order, the backlog newest first by the `created:` each epic and story
carries, the newest delivery first — so two views never sort the same backlog differently. The status a person
asks for is short: what runs, what waits for them, what comes next and the totals; every story, one story or one
epic only on request.

## The project description

Before the first story, two files describe what is to be built and a third, optional one describes
the designed cut. They are written with the person who decides, one question per heading, and nothing
in them is invented: a stage that reads an invented look builds it.

**The product** — `overview.md`:

| Heading | Says |
|---|---|
| What and for whom | the product in two or three sentences, and its actors |
| Surfaces | pages, notifications, an API, a tool — and on which devices |
| How it works | the main flow across epics; where state lives and what is persisted |
| Look and feel | style direction, language, accessibility level, the styling approach |
| Qualities | security and authorisation stance, privacy, performance, availability |
| Not part of the product | what it deliberately will not do |

**The technical decisions** — `tech.md`:

| Heading | Says |
|---|---|
| Stack | language, framework and build tool |
| Frontend approach | server-rendered pages, a client application or none — and what that excludes |
| Persistence | where state is kept and how, and what the product does not use |
| Runtime | where and how it runs |
| Integrations | the external systems it talks to |
| Version policy | how dependencies are chosen and kept current |

**The designed domain** — `domain.md`:

| Part | Says |
|---|---|
| Bounded contexts | each context, its responsibility and its subdomain type (core, supporting, generic) |
| Relationships | upstream and downstream, the pattern, where the translation happens, and the reason |

`domain.md` holds no glossary. It describes the contexts, their subdomain types, their relationships and the
domain as a whole; the details go into each context's own glossary, `spec/<context>/glossary.md`, from the moment
the context is designed — before it has a line of code: the terms, the operations and the events as the people who
own the domain say them, each with the word the code uses and its kind. The words shared by several contexts go
into `spec/shared-kernel/glossary.md`. One place per word: a second copy beside the first drifts apart from it,
and a stage that reads the stale one plans with words the context no longer uses.

The glossary names **operations as well as terms**, because a verb is a modelling decision, not a
translation. A domain word can name more than one operation with a different effect: the German
*anlegen* covers *create* (the thing comes into existence) and *add* (an existing thing goes into a
collection); *löschen* covers *delete*, *cancel* and *archive* (gone, or kept with a state). Which one
the operation is says where its invariants live. A model that has to translate the word picks one of
them, and the next run may pick another;
where the glossary gives the code word, every run uses it. So the code word of an operation is decided
before the first story: the description names the operations it already knows, and the backlog skill
asks for each one a story brings.

The questions behind the domain part follow the grammar of Event Storming, without the workshop: first
the **domain events** — what happened, in the past tense, in the words of the people who own the
domain, because people agree on a fact more readily than on a procedure — then the **command** that
caused each event, the **aggregate** that accepts the command and holds the invariants, the **read
model** a person looks at to decide, the **policies** ("whenever this happens, do that") and the **hot
spots**, the questions nobody can answer yet. An event, a command and a read model each become a
glossary line; a hot spot becomes an open assumption. A read changes nothing, so no event names it and
the event-first question never reaches its verb: how a person calls looking at a read model — *list*
or *show* — is asked on its own and entered with its code word, like any operation.

Where the words can be looked up, they are looked up **per bounded context** before the question is
asked: a published standard of the context's subdomain, the vocabulary of widely used systems in that
field, and above all the operations those systems keep apart although they look alike — holding an
amount and collecting it, returning goods and refunding money. *Cancel* in a payment context and
*cancel* in an ordering context are different operations, so a lookup for the whole product finds the
wrong one. What the lookup finds is offered with its source; the people who own the domain decide. A
generic context usually adopts the field's vocabulary, a core context keeps its own and takes the
distinctions.

They hold decisions, never code design. "The client keeps the draft; the server stores what is
submitted" belongs in the product; "server-rendered pages, no client framework" in the technical
decisions; an endpoint or a package in neither.

Two failures make the description the first artefact rather than an optional one. A decision nobody
took lands in the first story that needs it. There it surfaces as a plan that stops for a human, at
the moment nobody is there to answer. And what no artefact states does not get built: a build stage
that makes the smallest change that works builds a page without a stylesheet, correctly, when no
look was stated. So the backlog skill writes no story while the product or the technical description
is missing, and it checks each new story against all three before the story is released: a context
not on the designed map, an actor or a surface the product does not have, a need the technical
decisions exclude — each is a question asked while the person is there. The stages plan and build
within the description, and a change that contradicts it is a review finding.

The project instructions name the three files and bind every implementation to them — a stage of the
factory, and a person developing by hand in a session alike: read them first, and treat a
contradiction as a finding, not as something to fix in the code. A session has what a stage has.

## The backlog contract

The backlog is markdown with front matter, one file per item, readable and reviewable without any
tooling — no database, and no JSON as the source of truth.

```text
product/epics/
  <epic>/
    epic.md              the epic
    <story>/             one story, a folder named after its id
      story.md           the story, with its state in its front matter
      decisions/         its questions and acceptances, one file each
      findings.md        the judge's confirmed findings, kept once it is delivered — with origin and outcome
```

One shape for both: a folder and its file. Everything that belongs to a story lives in its folder.
Stories stay with their epic for life. *Backlog* is a view — the stories that can be pulled:
approved, not delivered, their dependencies met — not a folder things move in and out of. A story's
id is unique in the whole project; a second one under the same id is refused, naming both.

An **epic** carries four mandatory fields, and a story whose epic is missing one of them is
refused before any planning starts:

| Field | Meaning |
|---|---|
| `intent` | why the epic exists — the problem, not the solution |
| `goal` | what changes for the user when it is delivered |
| `metric` | the **outcome event** that measures it (see below) |
| `domain_contact` | who answers domain questions for this epic |

This is not bureaucracy. A stage that cannot read the intent invents one, and an invented intent is
indistinguishable from a stated one once it is in the code.

**An epic may wait for another.** `depends_on:` in the epic names the epics that must be delivered before its
stories start; an epic is delivered when every one of its stories is. Without it, epics run side by side
where the factory runs more than one story, and the earlier epic first where it runs one. The order is
written down, never assumed: an epic that names no epic there is, itself or a cycle is refused.

A **story** names the bounded context it changes — a context the designed map already carries,
built or not yet — and states its acceptance criteria as observable end-user behaviour. Each criterion is a
scenario with a **key**, grouped under the business rule it illustrates:

```markdown
## Acceptance criteria

### Rule: An entry nobody has recorded is not an error

#### shows-empty-state (happy path)
- Given the reader has recorded nothing
- When they open the list
- Then they see an invitation to start
- And no error is shown

### Rule: The newest entry comes first

#### lists-newest-first
- Given entries recorded on Monday and on Tuesday
- When the reader opens the list
- Then Tuesday's entry is shown first

## Out of scope

- Archiving entries — a story of its own.

## Assumptions

- open: Does an archived entry still count towards the list?
```

A scenario may carry a `Title:` line under its heading; without one, its title is the key in words. The
scenario's end-to-end test carries that title verbatim as its display name, and the gate checks it: two
implementations of one story then name the test alike, and a test report names the scenario it proves.

A scenario has exactly one `When`. Two triggers are two scenarios, and every rule has at least one
scenario. A check can count both, and does. Concrete values belong in the steps, because a value is
what turns a range or a default into a question someone answers. A criterion may also be one line,
`- <key>: <criterion>`; the scenario form is what makes the gaps visible. `## Out of scope` names
what the story deliberately leaves to another, so no stage builds it on the way.

The key is lowercase, hyphenated and names the behaviour. It is committed: the test stage records it
next to the test that proves it, and the gate joins the two on it. A running number would point at
nothing the moment the list is reordered.

`## Assumptions` is the asynchronous channel to the domain contact — one line per assumption, `open:`
or `answered:`. An assumption is a question, never a decision the team took itself. A story whose
criterion silently answers one of its own open assumptions is not ready; that contradiction is worth
finding before the code exists, not after.

A `status` field (`draft` / `approved` / `superseded`) carries the one thing no script can check: a
human released this story for building. The most expensive mistake is well-built wrong code.

**A run asks no one.** Before its questions are asked, a drafted story is read by three readers that
did not write it, each in a context of its own: one explains the story back — what is built, for
whom, what is observable at the end — and the paraphrase is compared with the story; the other reads
it against its sources — the context's glossary and spec, the stack profile, the code the story
names and the rules the profile switches on — and lists what contradicts them, what two readings
would build differently, what seems to hold already and what the rules would refuse; the third reads
the project's own code as far as the change reaches and names the decisions its plan would otherwise
stop for — a write across a context boundary, a type two contexts would share, a test that pins the
behaviour the change alters — and the criteria that hold already. Where a source
decides, the story is corrected without a question; a reader cites its source by an anchor — a glossary term or
a heading, a criterion's key, a table row by its first cell, a code symbol by its definition — and the gate finds
the anchor and the cited word in its section, so an invented source becomes a question, never a correction, and a
line moved around the anchor stops nothing. A record from before anchors cites a line; where that line moved and
the word stands elsewhere in the file, the record is stale and the readers read again. What stays open joins the
question pass below. The record — the story's digest, each reader's state, every row and what became
of it — lies beside the story as `review.md`, and from the contract that brings it a release waits for
it. A question a run still asks is checked against it: if the story's sources showed it, the miss is
counted, and its correction goes into the readers' brief or into a script of the backlog check. The
critic also places the story — one right solution with its context in the sources, or several by taste
— and where a look at acceptance is asked for, only the second waits for it.

**A story is planned when it is written, not when it runs.** A question the story leaves open stops
the plan stage later, at the moment nobody is there to answer it. So before a story is released, the
backlog skill goes through a fixed list of questions against the story, the project description and
the code the story touches, while the person who writes it is still there:

- Does a trigger or an outcome need a way in the system does not have yet — a page, an endpoint, a
  message — and who may use it? The question asks *whether*, never *which* one to build.
- Is the story's context on the designed map, and does it need nothing the technical decisions
  exclude — a second persistence, a client framework on server-rendered pages?
- Does the story rely on an external system neither the designed map nor the technical decisions
  carry? Then it is a question about the description first, and the system's contract belongs
  there, not in every story.
- For every input: the format, the allowed range, what happens at the boundaries. Every limit gets a
  scenario on each side: "1 to 200 characters" is 200 accepted and 201 refused, 1 accepted and an empty
  value refused. A limit whose refusal alone is written leaves its acceptance without a test.
- For every order: a scenario that changes an item in the middle, not only at the ends.
- For every default: one stated value.
- For every dependency: what the user sees when it fails, and after how long a slow answer counts
  as a failure.
- For every state a rule names: each transition, including the case where two sources of the same
  value meet.
- Which behaviour the system shows today will look different afterwards?
- Does a scenario already hold before the build? "Nothing is shown" is often true today, because
  the element does not exist yet. Such a scenario is a guarantee for the existing tests, not a
  criterion, and a gate refuses a criterion that is green before the build.
- Can a user probe or exhaust a rule by repeating it?
- Does every rule have a scenario, and does every scenario have one cause?
- Is every scenario's `When` an operation the glossary names, with its code word? A verb the glossary
  lacks is asked as its effect — what exists before the step and after it, and whose state changes
  (does the thing exist before, or does the step create it? is it gone afterwards, or kept with a
  state?) — never translated by whoever writes the code.

What the project description already answers is not asked again. What stays open becomes an `open:`
assumption, and a story whose open assumption fixes an observable result stays a draft.

## The living spec: stories are changes

A story says what is to change; it does not stay true. A later story changes the same behaviour, and
the first one, still in its folder, says what no longer holds. So what holds lives in one place of its
own: `product/spec/<context>/`, per bounded context, carrying every criterion that holds today — in the story's
own shape, a scenario under its rule or a line — and under each the one test that proves it. No status, no ticks,
no story id: what stands there holds. A criterion without a test line, or with a red test, is visibly unproven,
readable without any tool. Flows across contexts stand in `product/spec/journeys.md`.

Within a context, what holds is grouped by **feature**: `product/spec/<context>/<feature>/scenarios.md`, and the
context's own `scenarios.md` for what belongs to no feature. Not by epic: an epic is a change like a story and is
over once delivered, while a feature lasts — a later epic extends it or rebuilds it. A feature is a word of the
context's language, with its glossary entry; it is born in the plan of the story that first needs it, and a person
accepting that story sees it come. A story names one feature; criteria of two are two stories.

A criterion's key is unique within its context and names one behaviour for good. That makes the change
a story carries computable. The person writes the wish in their own words — new criteria, and where
behaviour the system has changes, a sentence under `## Changed expectations`. The plan reads the spec
and derives the delta by key: what the story adds, what it changes, what it takes away, which rule it
rewords, and where a criterion moves from one feature to another — the key stays, it is unique across the
context. A check holds the delta to the story and the spec, and to one rule above all: nothing that
holds changes without a person's sentence behind it — the story's changed expectations, or an answered
question. Where neither says it, the plan asks.

The person who accepts a story sees what the spec will say: per criterion what is added, changed, taken away —
with the reason — or moved, and a new feature named. They accept what will hold, not only the story. The gate that
delivers merges the delta — after that acceptance, where there is one — writes each criterion's test line, and
checks the spec's shape before it writes: a key twice, a scenario without its trigger or its outcome, a feature
without its glossary entry stop it. Nothing else writes the scenarios. Stories delivered side by side meet at
the merge: the gate checks the delta again against the spec as it stands then, and a criterion another
story changed meanwhile is a question, not a silent overwrite. From then on the story is history; editing
it changes nothing that holds, and a change of delivered behaviour is a new story. The context's
glossary stands beside its scenarios: the language of what holds, kept by the glossary work as before.

Two questions, two places: *which stories are done, by whom?* — the stories' front matter; *what holds
today?* — the spec. Two implementations of the same backlog end in the same spec, criterion by criterion, and in
the same order: a rule's criteria stand as the story that delivered them last lists them, whichever of them arrived
first.

## Ideation: which problem is worth solving

An epic states why a body of work exists and which outcome event measures it. Where those two are not
clear yet — someone brings a problem, a goal, a key result or simply a wished deliverable — a step comes
before the backlog: finding out which problem is worth solving, and how anyone would know it got better.

The step writes one report per topic, `product/discovery/<topic>/discovery.md`, in a fixed shape:

| Section | What it holds |
|---|---|
| Problem | what should go away, for whom, without the solution |
| Users and evidence | who has it and what shows it, each claim with its source |
| Options | at least two ways, doing nothing included, each with its main risk |
| Outcome | the fact the system records when the problem is solved for someone |
| Risks and open questions | what is unknown, and who could answer it |
| Proposed work | one proposal per epic worth doing: intent, goal, metric, domain contact |
| Proposed description changes | optional: what the findings change in the project description — other users, a new "what it is not", a new quality; one per heading, cited |
| Sources | every source once — a web page with the date it was read, a project file, an excerpt |

A wished deliverable is one option, not the problem. Interviews and tickets the person hands over are kept
as anonymised excerpts beside the report unless the person says otherwise; the originals stay in a folder
version control ignores. The questions are fixed and asked in order, the shape and the citations are
checked; the research is not deterministic, so its result stays a proposal, and a person chooses. A
released proposal becomes an epic that links its report, and the backlog takes it from there. A released
description change goes to whoever writes the description; the report itself never edits it.

## Outcome events

An epic's `metric` is a **domain or integration event whose publication in production is the
evidence that the epic delivered**. Not a story count, not a burndown, not "feature shipped".

The reason is that a story can be complete and an epic still worthless. Every criterion may be met,
every test green, the documentation current — and nobody uses the thing, so the problem in the
epic's `intent` is untouched. A story count measures the team's motion; an outcome event measures
the change in the system's behaviour that the epic existed for.

Because DCA applications already publish domain events for the facts that matter, the metric is
usually a name that exists:

```text
metric: OrderPlaced          # the epic's point was that orders can be placed at all
metric: CartRecovered        # the epic's point was that abandoned carts come back
metric: StockChanged         # the epic's point was that an operator reacts before stock runs out
```

Where the event does not exist yet, that is a finding rather than a problem: the event is part of
the work, and naming it in the epic is what makes the epic measurable. Where an application keeps an
event publication log — a record of the events it published, which the event-driven patterns in this
guide produce anyway — that log is the measuring point, and no separate analytics apparatus is
needed to answer whether an epic delivered.

Two failure modes to avoid. An event named after the *implementation* ("row inserted", "endpoint
called") measures that code ran, not that anything happened for anyone. And an event that fires on
the way in ("checkout started") measures intent, not outcome; the outcome is the fact at the end of
the flow.

### Validation: the outcome can happen

Naming the event is half of it. The other half is that the code publishes an event of that name — and
nothing compares the two unless something is made to. A stage that translates the story's verb on its
own (*add* where the epic says *create*) produces an application in which every criterion is met and the
epic's measure never fires, because the event it counts is called something else.

So the story after which the outcome can happen — the step that completes the flow — says so:

```yaml
publishes: OrderPlaced
```

Two gates then hold it, one on each side:

| Gate | Checks |
|---|---|
| plan | the name is a word of the epic's `metric` — two names for one outcome are found before a line of code |
| document | the production code declares a type of that name, and a file the story changed — the aggregate that raises it, the use case that publishes it — refers to it |

The reviewers and the judge read the epic too, so a synonym that slips past a gate is still a finding.
A journey (below) then guards the way to the event once the epic's stories are delivered.

What the pipeline checks is that the outcome **can** happen: locally, in CI, without users. Whether it
**does** — the event counted against a target after the deploy — is operations, and needs a running
system with real users. The outcome event is the hook that measurement attaches to; the pipeline
does not pretend to be it.

## The stages and their hand-over files

One story runs through six stages. Every stage is a **closed assignment**: it reads the story and
its predecessor's file, and it writes exactly one file of its own. No stage relies on a
conversation, so a stage can run in a fresh context, in a separate process, or on another day
without changing the result.

| Stage | Reads | Writes |
|---|---|---|
| plan | the story, the project description, the story's context's glossary and the generated context map if present | `.dca-factory/runs/<story>/plan.md` |
| test | the story, `plan.md` and the files it names | `.dca-factory/runs/<story>/tests.md` — with the criterion-to-test table |
| build | the story, `plan.md`, `tests.md` and the files they name | `.dca-factory/runs/<story>/build.md` |
| tidy | the story, `plan.md`, `build.md`, the files the story changed | `.dca-factory/runs/<story>/tidy.md` |
| judge | the story, all predecessors, the story's diff, the product and the technical description | `.dca-factory/runs/<story>/judge.md` — with a verdict |
| document | the story, all predecessors, the story's diff, the project's documents | `.dca-factory/runs/<story>/document.md` |

**After the last gate, the integration.** Where the factory runs a story on its own branch, the last gate
does not deliver it: the main line is merged in, the story becomes one commit, and an integrate gate holds
that tree to the tidy gate's checks once more before the main line takes it. Where git stops on a conflict,
an integrate step resolves it in the story's worktree and writes `.dca-factory/runs/<story>/integrate.md`.
A story that resumes after waiting takes the main line in the same way before its next stage. Where such a
merge changes one of the story's own tests, the record of it failing is about the earlier version: the story
goes back to its test stage, which records the merged test as it now is, before build and tidy run again —
never as a question to a person.

**The builder stages share one context, the judge never the builder's.** By default plan, test and
build run one after another in a single context, each still writing its own file and each still gated.
After the build gate one review reads the built change in a context of its own; then tidy starts a fresh
session, told what to read — the change, the list of changed files and the review's kept findings — and fixes
the findings of its change. Resuming the builder's context for tidy re-read the whole build for a small change,
so tidy does not. Sharing the builder stages still costs less, because each stage builds on what the one before
read instead of reading it again. What it gives up is that the build stage knows how the tests were written. The gate compensates
for that: it binds the red proof to the tests as they were seen failing, and a check outside the shared
context confirms that the red proof exists and runs the build and tidy gates again. The judge starts in
a context of its own, because a review by the context that wrote the code is the self-assessment the
gates exist to replace; the document stage may follow it in that context, since it writes no code. A
project that wants one context per stage says so once, and every run starts them separately.

**A stage works from its brief, and its file says which.** What a stage is told is not a prompt somebody
wrote once and tuned since. Every instruction is a rule of its own, with an id, the stages and the kinds of
story it holds for and its words; a frame per stage places the rules among the text around them — the file's
form, the examples — and one frame holds what every stage is told. For one story and one stage, the factory
puts these together into the stage's brief: the rules that hold for that story's kind and no others, the gate
rules the stage will be measured by, the skills it loads for its craft. The same story and stage give the same
brief, so a run can be repeated and two runs compared. The stage's file begins with the brief's digest, and the
gate after the stage refuses a file that names another brief or none: what a stage was told and what it did are
then one record, not two that may differ. What a stage hears and what its gate checks stand in one rulebook,
side by side, so where the two say different things, it shows.

**A running stage can be followed.** Every stage writes its tool's output as it happens, one event per
line, so a person sees which files a stage reads and writes and which commands it runs while it runs —
not only the hand-over file at its end. A stage runs without a person to grant a permission: a command its
allow-list does not cover is refused, and the stage spends a turn on another way. Those refusals are
counted per stage, so a stage that keeps reaching past its allow-list shows, and its prompt is the place to fix.

**What a story changed is recorded, not reconstructed.** Around every stage the pipeline records
which files changed, and after it the whole story's diff. The diff is taken against a snapshot of the
working tree at the story's first stage, so a repository without a single commit gets one too.
Every hand-over names its files: what the plan expects to change and what a later stage should read,
the tests written, and the files build and tidy touched, which a gate checks against what actually
changed. The next stage opens those files first. A stage that has to rebuild the diff itself
explores the repository, and that exploration is paid again on every turn of the stage.

The **plan** names the elements that change — aggregates, value objects, use cases with their ports,
adapters — in the project's own vocabulary, and gives every criterion its test level from what the
project can run *today*: the one scenario the story marks as its **happy path** end to end, every other
scenario integrated — a business outcome through the use case's input port, a text or status only an
incoming adapter produces through that adapter against a stubbed port — `browser-only` with a reason where
only a browser observes the outcome ([Test Levels](../topics/testing-levels.md)). It names the invariants of
every domain type it changes, the guards included, or says why a type has none. It backs every statement
about the code with a file and a line. It writes no code.

The **test** stage writes one test per acceptance criterion at the level the plan gave it — an external
system stubbed at the protocol, never mocked at the port — plus a unit test for every invariant the plan
names, and records the mapping:

```markdown
| criterion | test |
| --- | --- |
| shows-empty-state | com.example.reporting.MonthlyReportPageTest#showsEmptyState |
```

Four habits make such a test prove what it names, and the reviews of many runs found each missing again and
again. A test starts from a state it sets itself — the suite empties what its tests write before each one, or
"the list is empty" can never be the start. It asserts the element it is about, never the page's whole text,
where "disabled" is true as soon as anything is. And a criterion's test above the unit level runs through the
real use case: a test that replaces the input port it is about proves the replacement. The last one a check
can count, and does — only a test of an adapter's translation stubs the port, by design. And every assertion
could fail: with the behaviour absent, it turns red. An assertion on a mechanism the code does not use, a count of
something nothing writes, an absence that held before the story began — each is green whatever the code does, and
a judge that reads it as proof passes a criterion nobody tested.

An invariant's unit test has to show that it guards its rule, too. Where the rule is new, its test is red
before the build, and that run is the proof. Where the rule exists already, its test is green from the start and
proves nothing by being green: the stage writes a **break** beside it — the smallest change to the production code
that turns exactly that test red — and the gate applies every break to one scratch copy of the project, running
only the test it is for. A test that stays green under its break does not guard the rule it names, and the gate
refuses it.

It adds only the stubs the test sources need to compile, and a stub **refuses to answer** — it
throws rather than returning a value, even an empty one. A stub that returns the answer a criterion
expects makes the test green before any code exists, and a green test at this point proves nothing.

The **build** stage makes those tests pass with the smallest change that works, following the plan's
change list. An element the plan did not name is a sign the plan was wrong: it is noted, not quietly
added — a guard in a domain type the plan did not name as an invariant included, since no test asked for it.
It never changes a test to make it pass.

The **tidy** stage is the refactor half of red–green–refactor, which the build stage deliberately
leaves undone. It works only inside the story's footprint, changes no test and changes no behaviour.
A tidy stage that changes nothing and says why is finished, not skipped.

The **judge** stage decides whether the story goes on, and returns one of three verdicts (below). It does
not review the change a second time: the one review before tidy checked it against the rule sets — by default
Domain-Driven Design (the model and its language), hexagonal architecture (the boundaries and the direction of
the dependencies) and clean code (the craft), the outside view that names no method. A project adds further rule
sets, the most common one being the conformance to its own architecture — for a domain-centric one, its
conventions, building blocks and rules. The judge checks every finding tidy marks fixed against the code and
confirms the open ones, each with its anchor behind it.

The **document** stage brings the glossary, the context map and the project's reader documentation
in line with what the story changed, and it carries the same duty of proof as the code: every path,
file, class and command it names must exist, checked rather than remembered, and written as it
resolves from the project root.

## Gates

Between the stages runs a **gate**: a deterministic check, callable from the command line and from
CI, that verifies what a stage may not decide for itself. It is not a review and it has no opinion;
it either finds the evidence or it does not.

| Before | The gate checks |
|---|---|
| plan | the epic is complete; the story is well-formed, released, marks exactly one happy path, and its context is on the map |
| after test | every criterion is mapped to a test; the test exists in the sources; the test sources compile; **every mapped test is red**; an end-user test belongs to the happy path or a `browser-only` scenario |
| after build | every mapped test is green **and was recorded red by the test stage**; the architecture suite passes; the formatter passes; every file the plan names `new` is there and every one it names `removed` is gone |
| after tidy | the same checks again — the stage's whole claim is that nothing changed |
| after document | every path and identifier the stage claims exists; every glossary row says how it was checked |

Three details in there are worth more than they look.

**A missing test looks exactly like a red one at the runner.** So the gate first finds the test in
the sources; without that, "red before the build" certifies nothing.

**A run that matched no test at all exits successfully on some runners and unsuccessfully on
others.** Neither outcome is evidence. So a mapped test is run with the command that covers the
source set the test actually lives in, and a test in a source set no command covers is a
configuration error rather than a verdict.

**Neither an exit code nor a message says that a test ran.** An exit code says how a process
ended; a runner that never found the test can exit exactly like one whose test failed, and a
crashed test host does too. Output is no better: a runner that prints "no tests found for
<selector>" says something different for every selector while executing nothing. The only artefact
that states what was *executed* is the runner's report — and every ecosystem can write one in a
format two parsers cover, so requiring it costs a project a flag, not a rewrite. Where a stack
genuinely has none, weaken the check explicitly and print that weakening next to every verdict it
produces; a silent weakening is the same as none.

**A report is evidence only if it is *this* run's and *this* test's.** Two ways to be wrong about
a report, and both look like a pass. A file left by an earlier run still lies where the reader
looks, so a runner that finds nothing now inherits yesterday's verdict — which means a report
counts only where its content changed or its timestamp is younger than the invocation, read against
the filesystem's own clock rather than the process's. And a report that names a *sibling* of the
mapped test says nothing about it: where a runner reports display names instead of method names,
the mapping has to come from the declaration in the code, never from membership of the same class.
Not even a single reported case settles it — a filtered run is no promise that the filter was
honoured, so that one case may be the sibling, and attributing it would let one test's outcome
decide another's criterion. Either a name matches, or there is no evidence.

**A test that was never red proves nothing.** The test stage records which selectors it saw fail;
the build gate accepts a green test only if it is in that record. This is what closes the gap
between "the criterion is met" and "something green exists".

A command the project has not declared is **skipped and named**, never failed. A gate that fails on
something nobody configured gets switched off, and then there is no governance at all. The one
exception is one the project writes itself: a `required:` line in the same file names the checks
that must hold, and a required check that is missing or ran nothing fails.

The same commands belong on the **commit** as well. Tool configurations do not travel between
editors, but every tool commits through version control, so a pre-commit check that runs the
project's own compile, test, architecture and format commands is the boundary that holds for
everyone. Keep it to what a developer will wait for; a check that takes minutes gets bypassed, and
then it guards nothing.

### Where a refusal sends the story

<!-- generated from the factory's rulebook, the flow of a story as its rules say it; regenerate it, never edit it -->
```mermaid
flowchart LR
  gate_before_plan(("✓")):::gate
  plan["plan"]:::step
  test["test"]:::step
  gate_after_test(("✓")):::gate
  build["build"]:::step
  gate_after_build(("✓")):::gate
  tidy["tidy"]:::step
  gate_after_tidy(("✓")):::gate
  judge["judge"]:::step
  document["document"]:::step
  gate_after_document(("✓")):::gate
  integrate["integrate"]:::step
  gate_after_integrate(("✓")):::gate
  delivered(("delivered")):::done
  gate_before_plan --> plan
  plan --> test
  test --> gate_after_test
  gate_after_test --> build
  build --> gate_after_build
  gate_after_build --> tidy
  tidy --> gate_after_tidy
  gate_after_tidy --> judge
  judge -- "The judge decides whether a story goes on" --> document
  document --> gate_after_document
  gate_after_document --> integrate
  integrate --> gate_after_integrate
  gate_after_integrate --> delivered
  plan -. "again" .-> plan
  gate_after_test -. "again · 26 checks" .-> test
  build -. "A green test is the version that was seen red<br>A changed test is recorded red again before building<br>A test that cannot pass for its own code goes where the stage table routes it" .-> test
  gate_after_build -. "again · 22 checks" .-> build
  tidy -. "A green test is the version that was seen red<br>A changed test is recorded red again before building" .-> test
  gate_after_tidy -. "again · 20 checks" .-> tidy
  judge -. "again" .-> judge
  judge -. "The judge decides whether a story goes on" .-> build
  judge -. "The judge decides whether a story goes on" .-> test
  gate_after_document -. "again · 15 checks" .-> document
  document -. "A story waits for a person's acceptance before it counts as delivered" .-> plan
  gate_after_integrate -. "again · 16 checks" .-> integrate
  integrate -. "A story reaches the main line through the integrate gate" .-> build
  classDef step fill:none,stroke:none,font-weight:bold
  classDef gate fill:#148f96,stroke:#148f96,color:#ffffff
  classDef done fill:none,stroke:#1c2433
```

A refused gate sends the story back into the stage it follows — a round. Three rounds without convergence stop the
story, and a person looks. Some outcomes send it further back: a test changed since it was recorded red goes back to
the test stage, the judge's requested changes go to build or to test, a correction from the acceptance starts over at
plan, a refusal on the main line goes back to build. Each label names the rule that decides the way; the factory's
rulebook says when it applies, how it comes out and why.

## What the project declares

Nothing above knows how your project builds. That knowledge lives in one file the project owns —
build and test commands, one entry per test source set, the architecture suite, the formatter — plus
the backlog, the glossary and the context map it keeps anyway. A stage asks the project; it never
assumes a build tool, a test framework or a directory layout. The file can be prefilled by
detection — one small description per build tool, browser runner or formatter the setup recognises —
and a person corrects it where detection is wrong; detection is never consulted during a run, so the
file stays the one contract. The formatter appears twice: as the check the gate runs, and as the
command that corrects the formatting, which the stages that write code run before they finish.

The same file says whether the project drives a browser: the runner's name (`browser: playwright`) when
its end-user command runs a browser suite, `none` when it deliberately has none. A criterion only a browser can observe then
gets a browser test; with `none` the plan takes the next lower level and says what that cannot show.
Unset, such a criterion stops the plan once for the stack decision rather than degrading every story.

The same file may name the model each tool runs a stage on, as a key bound to the tool
(`model.<tool>.<stage>`). It is bound to the tool because a model's name means nothing to another
tool: an unbound key in a shared profile breaks a colleague's run with a different tool at the first
stage it names. The process itself names no model; which stages can run on a cheaper one without
the review finding more is the project's to measure. A stage run in its own process sees only the
project — its skills, its settings, the craft the profile names — and not the plugins or servers of
whoever starts it, so two people get the same pipeline.

Two consequences. Adding a capability (a formatter, a second test source set, another rule set
for a writing stage to carry and the review to check) is a line in that file, not an edit to a stage. And a stage that would break in a
project without your domain in it is wrong: the process is general, the project's knowledge is the
project's.

## Escalation: the three answers a run may not give itself

The judge returns exactly one of three verdicts, and the third is the reason this list exists:

- **pass** — the criteria are met and no confirmed defect blocks them.
- **changes-requested** — confirmed defects go back to the build stage with their evidence. Count
  the rounds and stop at three: a loop that will not converge needs a human, not a fourth attempt.
  A planned change left undone is such a defect — ranked a minor, it is recorded and delivered, and
  the plan quietly stops being what was built. One case is not: an addition the build left out on
  purpose, with its reason recorded, where the code bears the reason out — every criterion met, no
  planned rule lost, no convention asking for it. Then the plan was wrong and the code is right; the
  judge names the deviation as a minor and does not stop the story over it.
- **story-conflict** — the story or the plan is wrong. This never goes back to the build stage. A
  correction that changes an agreed criterion must not happen silently; the story is the contract,
  and a human decides it.

**A verdict is weighed by its rows, and a finding's origin is computed.** For every confirmed defect
the pipeline reads from the story's diff whether its line is one the story added or changed —
*introduced* — or code that was there before — *pre-existing*. A review that keeps finding old code
never converges: each round finds a few more old defects, and the story pays a round for every one.
So a pre-existing defect is recorded beside the story and costs no round, a blocker included; a
`changes-requested` whose blocking rows are all pre-existing goes on as a pass, and a `pass` over a
blocking defect the story introduced is no pass. From the second round on the judge reviews what the
round changed: a new blocking finding on a line the round did not touch, at a place no earlier verdict
named, is recorded as a minor. A defect names its class, and every instance of the class goes into
one round — fixing one instance a round is the loop again. A pre-existing blocker is offered to a
person as a task of its own.

**What became of a finding is computed too.** Every verdict is kept, and every blocking finding gets
an outcome at the next one: *repeated* (raised again), *fixed* (gone, its line changed), *dropped*
(gone, its line as it was) or *overruled* (a person's answer closed it). The story's findings keep
them with the outcome beside the person's own status, and three numbers say how the judge does on
real stories: the share of stories that pass on the first verdict, the judge rounds a story needs, and
the share of blocking findings dropped or overruled — its false alarms.

Two more questions belong to a human by construction, and a run that meets one of them stops and
says so instead of answering it:

- **A new bounded context, or a new relationship between contexts.** That is a decision about
  language boundaries and ownership, recorded as a decision and reflected on the designed map — never
  smuggled in by a story. A context that is designed and not built yet is no such question: the
  story plans it as new.
- **A surface the story's actor does not have.** If the criteria can only be observed through a page
  or an endpoint the context does not offer, adding one is a product decision, and where the surface
  needs a guard it is an authorisation decision as well. A guard nobody decided is a guard no test
  holds.

**The question is a file, and so is the answer.** A run that stops writes the question as a record
of its own — the story it blocks, the stage that asked, the options it sees, its recommendation —
never into a chat and never as an answer. Whoever decides answers through a command — `answer <record>
<option>`, with their name, the time and why, or `answer <record> --own "<words>"` where none of the options says
it — the words are then the answer the stage follows; `accept <story>`, or the same with a correction, for a look at a
delivered story — and the command writes the answer into that record, commits it alone and records the event; a
recommendation, a default, a timeout or an unsigned draft is not one. A skill that talks the answer through with the
person runs the command too, and never writes the record or a story's state itself: a model that writes the file gets
its form wrong now and then and leaves no event, so whatever counts answers would have to search the files for them.
The other changes of a story's state are commands as well — `reopen`, `confirm-owned`, and `backlog release`,
`supersede`, `deliver-by-hand`, `prove` —, each committing what it wrote and nothing else, and refusing with one line
and nothing written where the files do not allow it.
The stage that asked runs again with the answer in front of it — or, where the answer names an earlier
one (an answer that changes a test goes back to the test stage), that one — and a check that reads the record
— not the stage's word — refuses the story while the question is open and marks the record applied
once the stage has taken it up. Three things follow: the question survives the session, a second
person can answer it without the first one's transcript, and nobody can mistake a suggestion for a
decision.

## Journeys: a guard over what is delivered

An epic may name its **journey** — the flow through its stories that must never break, walked to its
outcome event. Written as an event timeline, each step is a command and the event it causes, ending in
the outcome event; a step whose command or event the glossary does not name is a question first. The journey test is a backlog item of its own (`kind: journey`) that depends on the stories
building its steps. It becomes ready when they are delivered and runs plan, test, judge and document —
there is nothing to build. Its gate expects the test **green**, the inverse of a story: every step exists
when it is written, so it is a regression guard, not a criterion.

An epic whose stories are all delivered and that has no journey is shown as **delivered, unguarded**: the way
to its outcome event has no test. That is a hint, not a stop. An epic that decides against a journey says so —
`- none: <why>` under `## Journey` — and is no longer named; silence decides nothing.

## Tasks: what keeps behaviour

Not every change is behaviour. Dead code, a method a port inherits and nobody calls, a placeholder file, copied test
helpers, a dependency to raise, a build to configure — no actor would notice any of them, so none has a criterion, and
a story would have to invent one to get past its red test. Such a change is a backlog item of its own
(`kind: task`): no criterion, a sentence of what changes in the code, and — where it settles a judge's finding — the
finding rows it closes. It runs plan, build, tidy, judge and document; there is no test stage, because there is
nothing new to prove. Its evidence is everything proven before: the build and tidy gates run the whole suite, and a
test that existed before the task may not change. Nor may the spec, with one exception: a task that regroups a
context by feature moves criteria between its features — key and text as they are, a new feature with its glossary
entry — and anything more is a story. The judge asks the one question that tells the kinds apart —
would an actor notice? — and a yes makes it a story.

The question also places what looks like a task and is not. A bug is a story: something an actor sees is wrong, and a
test shows it red. Taking a feature away is a story too: the absence is its criterion, and the scenarios that held
leave the spec with it. A task is only as safe as the suite under it — a framework upgrade that changes a default no
test covers passes as a task and changes behaviour all the same.

## Acceptance: a human looks before it counts

Every gate can pass and the page can still be wrong: four cards where two fit, buttons that page
through nothing. No criterion said otherwise, because nobody had thought of it — the story was not
wrong, only incomplete. That is found by looking, and a person who looks after the story is called
delivered has only one way left: a second story, which splits one piece of work over two names and
waits behind whatever else is ready.

**So a story with something to see stops before it is delivered.** Every check has passed; instead
of marking the story done, the last gate asks a human to accept it, in a record like every other
question: what to look at, criterion by criterion, and how to start the application. The story waits on
its own branch and reaches the main line only once it is accepted, so no other story builds on work nobody
has accepted yet — with several stories in a backlog that is what keeps a correction from landing on someone
else's code. The next story runs meanwhile: waiting holds no checkout.

**The answer goes into the same story.** "Accepted" delivers it. A correction is written into the
story itself — a criterion added or changed, the answer recorded as answered — and the story runs
again from its plan, in its own record of work, until it is accepted. Before a story is accepted,
every answer is a correction of it. After it, adding what the story left unsaid still is; changing
what it said is a new wish, and a new wish is a new story.

**Only where there is something to see.** A story without a page is judged by its tests and delivered
as before. How much the human is asked is the project's setting: none, every story with a page, or
every story. A person who is asked at every step stops looking; one who is asked when there is
something to look at does look.

**Sizes by name.** "Below about 760 pixels, two cards" is an answer nobody can check against the next
page. The product description names the sizes its pages are designed for — `s`, `m`, `l`, `xl`, each
with its upper width and the devices it stands for — and a story says "two cards on m". The names
stay when a width moves.

## Lessons: what repeats is counted, a person places the correction

A round corrects one story. The same question asked in the third story, the same finding confirmed in
the third, the same correction at acceptance in the second, is no longer a story's problem: it is a gap
in what the stages read, and every later story will meet it again. A pipeline that only corrects the
story in front of it is fast and never gets better.

**Counted, never guessed.** The pipeline already records what it needs: the questions a stage asked,
the findings the judge confirmed with their class, the refusals of a gate, the corrections at
acceptance, the assumptions a person answered, the terms the glossary check flagged. A signal that
repeats in enough stories — three for a question, a finding or a refusal, two for the rest — becomes a
lesson, with the stories it was seen in and, for a finding, the last story of the same kind without it.
No model assigns a kind, a key or a place.

**A person decides where the correction goes.** A lesson offers the places a correction can hold,
the recommended one first: a statement of the project description, a line of the agent instructions,
a criterion the stories of this kind lack, a glossary entry, an architecture rule of the project's own,
a check the profile runs at the gate — or, where the method or the pipeline itself got it wrong, a text
for the people who maintain them. The place decides how strong the correction is: a rule fails the
build, a line of text only tells. The person may also answer *not now* or *never*. The pipeline writes
none of it; the skill that owns the place does.

**A place is held to its effect.** An answered lesson is not asked again — unless its signal comes
back in three more stories. Then the place did not hold, and the lesson returns with the place it was
given. *Not now* returns once the evidence has grown; *never* does not return.

### What is left lying is cleaned up

A lesson stops new findings of a class; it does not remove the old ones. Where the open findings of one class in one
bounded context reach `cleanup.after` (10 by default), the factory drafts one task under the `cleanup` epic that
closes them and names the rule the code should follow — the place the class's lesson chose, the project's
instructions where they already say it. At most `cleanup.open` (3) such drafts wait at a time, the largest class
first; a person releases one like any task. `lessons --cleanup` lists the candidates without writing. The site is
cleaned before an agent copies what lies there.

A row names where its finding was seen; the plan finds it in today's code, and one no longer there is closed with the
rest, listed as already fixed. A row whose fix would change what an actor sees stays open and becomes a story. In a
task that cleans a test class, a helper may move into the test support and a duplicate test may go, as long as every
assertion is still made.

### What the factory knows, it writes itself

The list of files a stage changed is the factory's to know: the gate after the stage writes it into the hand-over,
and the stage writes only why. A refused architecture suite names the rules its failing test cases carry — the same
`DCA-…` ids in every language's report — so a lesson forms per rule. Linters run under `lint:` as a check of their
own, named by their command, never chained into the rule suite; the build and tidy stages run it in their own gate
and correct what it finds.

### Findings that are worth a row

**One review, rule sets by id.** There is one review skill, which holds the procedure and the format, and a
perspective is a rule set: a skill whose every rule carries a stable id, written `{#<skill>/<slug>}` beside the rule.
The rule sets a story is checked against are the carriers its writing stages load — plan, test, build and tidy —
that declare rule ids, so what is checked is by construction what was written with; a rule of a skill no writing
stage carries is dropped as `not-a-stage-carrier`. The runner starts one review process per story with all of them.
A project's own skill with rule ids counts the same way once a person names it as a carrier; the setup check
proposes it and never adds it.

**The review loads each rule set's index.** A rule set reaches the reviewer as its index — the parts of a change it
applies to, then one line per rule, its id and its words — written for the story from the skill as the project
installs it; the skill itself is opened only to understand one rule. The procedure, the examples and the reasons stay
out, so the review pays for the rules alone.

**A rule a check holds is not reviewed.** The review checks only what no machine checks. Where a check holds a rule's
condition in full — a check of the story gate, or a rule of the architecture rule suite — that check is the rule's
judge: the rule is left out of the index, counted at its top, and a finding citing it is dropped as `held-by-check`.
Which check holds which rule is written down where the check lives — the gate beside its checks, the rule suite beside
its skill, each with the set and maturity of its rules — never in the rule set, which stays free of any method. A
rule of the suite counts only where the project runs it: its set selected, not switched off or only warned, an
experimental one opted in. Where the factory cannot tell, the rule stays in the review. A rule a check could hold, or
one held by a check this project does not run, stays and is marked `checkable` with how, a candidate for the next
check; a rule no check could hold needs a reader and carries no mark.

**A finding is anchored or dropped.** The review writes one block per finding: the place, the anchor — a line of
the project's instructions, `rule:<skill>/<slug>`, or `term:<word>` from the glossary —, the severity, `must-fix`
or `should-fix`, and the defect. A deterministic sift keeps only findings whose anchor resolves and whose line the
story changed, writes them into `reviews.md`, the one file tidy and the judge read, and counts the dropped ones
with their reason; a report not in the form goes back to its reviewer once.

The reviewers write only findings anchored in a rule — a line of the project's instructions, a rule of the method, a
glossary word — on the story's own lines; none is a good result, a matter of taste is no finding, and a finding the
project already holds open is referenced, not written again. Tidy marks a review finding of its change `fixed-by-tidy`
or leaves it `open` with a reason; the judge checks the fixed ones, and a claimed fix that was not made is a major.
Lessons count every row, open counts and cleanup only `open` ones; a finding made in a cleanup task feeds no lesson of
the class it cleans. An applied answer leaves a story's review standing, and the gate before a stage ignores that
stage's stale hand-over.

## Without a session: requests

A person acts on the factory in one of two ways. In a session they talk to an agent, which runs the skill at once
and asks back in the chat. Without one — from a browser, a terminal, a tool that has no view of its own — they
write a **request**: one file that says what they want, checked when it is written, and worked by the factory at
once. The factory then is a process of its own: a page on the same machine shows its views, turns every press into
a request and keeps the factory working them while it is open — a story that runs never holds a request up, and a
story asked to run now takes the next free place before the backlog. Working the backlog off on its own is
separate, and stopping is a verb, never a signal. `up` turns it on. `drain` turns it off and keeps the factory
up: it takes no new story, and the stories that run finish. `drain --down` then ends the factory once the last of
them is done. `down` ends it after its running stage. Each verb writes one record the factory reads between stages,
between stories and while it waits, so the same word stops it on every system; the page's stop button is `drain`.

The page opens on where the factory stands: the cycle's four steps side by side, each with its count, the one item
that matters most there and the one thing to do about it — which item, the factory decides. Under them sits the
wish, and under the wish what became of each: written, asking back, failed, or the draft it became — a story, a
task, a finding settled —, until that draft is released.

A wish through the page is one thread, as it is one conversation in a session. Each wish opens a place of its own
under the backlog: the person's words and the files beside them, the draft as it was written, what each fresh reader
did with it — the comprehension reader's paraphrase, the critic's and the scout's rows, each corrected from a source
or asked —, the questions they left, answered right there, the second reading, and the release. Beside the thread
stands the draft as it is now. A wish's questions are answered in its thread, not under decide; decide keeps what a
run asks and what waits for a look. Every step, its words and its order come from the factory's view of the wish
(`factory.sh requests --wish <id>`), read from the request, the draft, the readers' record beside it and the decision
records that name the request — so the page and any other view show the same thread.

| | In a session | Through a request |
|---|---|---|
| who acts | the session's agent, in the chat | the factory, headless, with the tool the project names |
| when | at once | at once, beside any story that runs |
| asking back | in the chat | as a decision record |
| needs | an open session | the page open, or the backlog on (`up`) |

A request runs the skill a session would run, with the same words: a wish, a release, an answer, an acceptance, a
correction, a change to the description, a discovery. What the session gets from the person — the confirmation of
what they asked for — the request carries by being written; nothing is asked again. What the session would ask
and the files do not settle is not guessed: the skill writes it as a decision record, beside the story it
concerns or, where there is no story yet, as a record of the project's own, and ends. The request waits until a
person answers the record — on the page or in any session — and then runs again with the answer.

Three rules keep this deterministic. A request is checked when it is written and again when it is worked — an
answer to a record that has one, an option the record does not offer, a story that does not exist are refused with
the reason. The factory works requests in the order they were written, and never one about a story while that
story's stage runs. And what a request wrote is committed on its own, only the backlog and the description it
changed; a file a person had changed before stays as it was. The page decides nothing: which request a press
writes stands in the factory's own views, beside the session command the same press sends from a view in a
session. It is bound to the machine it runs on and opened with a token of its start, so no other web page can read
the factory or write to it.

## Several factories on one backlog

Two colleagues with a clone each see the same backlog, and both would start the same story: a factory knows only
which stories *it* runs. What keeps them apart needs no server of its own, only git. A push that would create a
branch the remote already has, from another commit, is refused — the first push wins, the second loses. So a
factory claims a story before it builds it: one empty commit that says who and which story, pushed create-only as
the story's branch. The one that loses skips the story and says who has it; the schedule shows it claimed
elsewhere. A remote that refuses the push for another reason — a branch rule — or a claim under the same id for a
different story is a question for a person, not a skip.

The factory never pushes the shared main line. A story is merged with the main line as the remote has it, delivered
on its branch — its state and the spec merge in one commit — and the branch is published for a person to merge,
through a merge request or a push. Once the main line says delivered, the next factory that looks deletes the
branch. Two published stories that touch one spec meet when the second is merged: it is delivered again against
the new main line, the spec merged again by key — never resolved by text. A claim nobody finishes stays until a
person gives it up; there is no lease.

It is cooperation, not security. Anyone who may push may delete a branch, and the claim keeps honest factories
apart; who may do what is the code host's permission model. Assigning stories to people, a tracker as the source,
opening merge requests — those are not part of it.

## Building one: what actually holds

Everything above is the shape. This is why it is that shape — each rule with the failure it
prevents, because a rule without its failure gets dropped the first time it is inconvenient.

### Evidence, never assertion

**An agent's report about its own work is not evidence.** It is the one sentence the whole
construction rests on. Every claim that decides whether a story is done must be checkable by
something that does not want the answer to be yes: a script, a build, a file on disk.

**A stage is finished when its file exists** — not when a delegation reports success. A mechanism
that says "done" and produced nothing has to be indistinguishable from one that stalled, or the
run waits for something that will never arrive. Check for the artefact; where it is missing, do
the stage differently and say that you did.

**A missing test looks exactly like a red test at the runner.** Both come back as failure. So
before "the test is red" means anything, the test has to be *found in the sources*. Without that
step, an empty test table and a correct one produce the same green run.

**A run that matched no test at all is not a verdict.** It exits successfully on some runners and
unsuccessfully on others — so one stack reads it as a passing test and another as a failing one,
and both are wrong. Therefore: pick the command from *where the test actually lives*, declare one
command per test source set, and treat "no declared command covers this test" as a configuration
error rather than a result.

**A test that was never red proves nothing.** Green after the code exists is only evidence if the
same test failed before it. Record which tests were seen failing, and require that record before
accepting green — otherwise a criterion with a mistyped, misplaced or trivially-true test is
certified as met.

**A stub must refuse to answer.** It throws; it never returns a value, not even an empty list. For
a criterion whose expected answer *is* the empty case, a stub returning empty makes the test green
before any code exists — and that test will never fail again.

**A report names what happened, not what the script can do.** A run that lists six stages after
one of them ran is the same self-assessment as an agent grading itself, in a place nobody thinks
to distrust.

### State lives in files

**Anything the run needs to remember is a file.** The round counter, the record of which tests
were red, which stage is next, what the reviewer decided. An orchestrator that remembers cannot be
resumed, cannot be handed to another tool, and cannot be checked afterwards — and its memory is the
one part of the run nobody can audit.

**State and protocol are two things, and they live apart.** What is delivered and what was decided
is state: it goes where people read and write — into the story's own front matter, written by the
gate alone, and into the records beside the story. What a run produced on the way — hand-overs,
marks, the journal — is protocol: it goes into a folder of its own that can be deleted without the
factory forgetting anything but history. A fresh clone without the run folder must show the same
delivered stories and the same next one; when it does not, state was hiding in protocol.

**A repeat round must be able to read why the last one was refused.** Hand the refusal on as a
file the stage is told to read. A stage that repeats blind reproduces exactly what was rejected,
and the loop burns rounds on it.

**A round belongs to the story, not to the machine.** A refusal whose cause no stage can change — a
build tool missing on the gate's path — is named as the environment's and stops the run once,
without counting. Counted as a round, it sends a stage three times against a wall it cannot move,
and the story stops as if it had failed.

**A test the story never touched is not the story's red.** A whole suite at the build, tidy or
integrate gate can go red in a test the story did not write, change or name — a stub slower than its
timeout under load, an order the suite depends on. The gate runs that test once more, on its own.
Green there, the gate passes, notes the test as flaky and counts no round; red again, the suite is
red as before. A test of the story's own is never run again: its red proof has to stay exact. A test
noted flaky in two stories becomes a finding of the project's own — it belongs to neither story — so it is fixed
rather than run again for ever.

**Resume where the files say, and check them before a stage reads them.** A run started on one story
begins at the state its files record, not at the first stage by default: a delivered story runs
nothing, an accepted one only its last gate. Where the file of the stage it resumes at exists, the
gate checks it on today's tree first. A report from a round the machine lost otherwise becomes the
next stage's instruction, and the stage fixes what is no longer wrong.

**A stage that runs again ends the pass after it.** A re-plan, a build after the judge asked for
changes: the files the later stages wrote describe work that came before, and a story resumed on
them skips every stage in between. They stay as the record; they no longer say where the story
stands. The last gate delivers only a story whose stages all ran, in order, in this pass, over a
judge's pass and the story as it was planned — a document written for an earlier pass delivers
nothing. A stage sent back that rightly changes nothing still ran in this pass: its file, left as it
was, holds for it. A stage that did not run is never recorded after the ones that did, or the pass
reads older than it is and every round is refused on a file nobody can make newer.

**A stopped run leaves nothing open.** A run stopped from outside — a signal, an interrupt, a closed
terminal — closes the stage it was in before it ends, and a run started at a stage the person names
begins afresh. Between two runs the story is the person's: a criterion changed then is a story that
changed after it was planned, and the story runs again from its plan — never a stage that wrote the
story.

**An answer that exists only in a reply is lost.** A scoping decision, an assumption the domain
expert settled, a reason for a deviation: if it is not written where the next run will look, the
same question comes back in a month with a different answer.

### A story on its own branch

**Code waits on a branch, state waits in one place.** Every story the factory runs gets a worktree of its own,
on a branch of its own. A story that waits — for an answer, for an acceptance — waits there, and the next one
runs. What is state does not go with it: the story, its questions and answers, the run's protocol stay in the
main checkout and the worktree sees them through links. A question written on a branch is a question the
inbox never shows, and an answer that lives on a branch is lost with it.

**A story resumes on the main line as it is now.** A story that waited — for an answer, after a restart —
is brought onto the main line before its next stage: moved where nothing of its own is in the way, merged
where it is, a conflict resolved before the stage starts. Whatever was delivered while it waited is what
the next stage builds on — a dependency added to the story meanwhile among it. And a story that gained a
dependency while it waited does not resume until that dependency is delivered.

**Delivered means on the main line, checked there.** A story is delivered when its code is on the main line,
not when its last gate passed in the worktree. The main line is merged into the story, the story becomes one
commit, and the gate runs once more on that tree before the main line moves. A story that passed against
yesterday's main line has proven nothing about today's. Where the main line moves while that gate runs — a
person's commit, another story delivered — the story is merged again and checked again; a moved main line is a
reason to repeat, not to stop.

**A delivery is committed where it is delivered.** Delivering writes state on the main line: the story's status,
the scenarios merged into the spec, the answers applied, the findings kept. That state is committed there with the
story, and nothing else of the main checkout with it. The next story starts from the main line's commits; a
delivered scenario that is only in a working tree is one the next story never sees, and asks about again.

**What runs is shown as running.** The steps the factory takes itself — merging, the gate on the merged tree,
the formatter — take as long as a stage and are journaled like one. A status that shows a story idle while the
factory works on it invites a person to start it a second time.

**A conflict is resolved, not chosen.** Where two stories changed the same lines, both changes hold: the main
line's, which a person already accepted, and the story's on top of it. Taking one side to make the conflict
go away delivers one story by removing another. What the project's formatter would correct in a
resolution is corrected by the formatter before the merge is checked; a mechanical repair is not a
round.

### One source, or two truths

**Never copy what you can point at.** A copied skill folder, a vendored knowledge catalog, a
duplicated template: each is a second truth that drifts silently, and the drift is invisible
precisely because both copies look right. Point at the source; where a copy is unavoidable, make
its staleness visible and say when it needs renewing.

**A copy that must exist gets a freshness statement, not trust.** Naming a knowledge source means
vouching that it is current — a citation from a stale catalog makes a wrong rule id look verified.
Whoever reads it cannot tell; whoever wrote it must. The method's own catalog, shipped with the
release that installs its rules, is the one source that is current by construction — a project set
up with the method names it, and every stage cites it; one that is not has nothing to cite.

**Instructions have a size budget.** Tools stop reading project documents at a limit and truncate
without a word, so an instruction past that point does not exist for them while its author
believes it is in force. Keep the always-loaded file short and put the detail in documents it
points at.

### Where a run must stop

**One stopped story need not stop the others.** Unattended, a run may set a stopped story aside, with
every story that depends on it, and go on with what can start; it ends when nothing more can, and names
what it set aside. A stop that concerns the whole run — another worker in the checkout, the run's own cap,
the guard's stop marker — still ends it. Retrying the stopped story in the same run would spend it on the
same refusal.

**Three verdicts, not two.** Pass and "fix this" are not enough: the third case is that the *story*
is wrong. That one must never go back to the builder, because a correction that silently changes an
agreed criterion replaces the contract with an opinion.

**A plan may not invent a way in for its actor.** If the criteria can only be observed through a
page, an endpoint or a consumer the system does not have, adding one is a product decision — and
where that surface needs a guard, an authorisation decision too. Both belong to a human. A guard
that arrives as a side effect of a story is a guard nobody reviewed and no test holds.

**A new boundary is not a story.** A new bounded context, or a new relationship between contexts,
is a decision about language and ownership. Recorded, then reflected on the map; never smuggled in
by the first story that needs it.

**The enforcement boundary is the commit.** Tool configurations do not travel between tools, and
whoever changes tools loses them silently. The commit is the one gate everybody passes through, so
the project's own compile, test, architecture and format commands belong there — narrow enough that
nobody has a reason to bypass it, because a bypassed check guards nothing.

### Configuration, not knowledge

**A command the project has not declared is skipped and named, never failed** — unless the project
itself declared it mandatory (`required:`). A gate that fails on something nobody configured gets
switched off within a week, and then there is no governance at all. Skipping loudly keeps the gate
installed and the gap visible.

**The process knows no project.** Build commands, test source sets, runners, formatters, the
reviewer for a perspective: all of it is the project's, in one file the project owns. A stage that
would break in a system without your domain in it is not a stage, it is a local habit.

**Model and effort are the project's choice per tool, never the process's, and a broken default must
not stop the run.** The process names no model; the project may bind one to a tool
(`model.<tool>.<stage>`, above), and without that key the tool's own default applies — otherwise the
pipeline is unusable wherever a default provider happens to be unavailable.

### Doctrine has to decide

**Where guidance can be read two ways, two builders produce two designs.** Two teams given the same
story, the same conventions and the same reference produced a repository finder and a composable
rule object — both defensible, because the decision guide let two of its own criteria fire at once
and never said which wins. The fix is not in either code base: it is in the sentence that failed to
decide.

**Fix a divergence at its source, or it returns.** Reconciling the two code bases leaves the
ambiguity in place for the next pair. Sharpen the rule, the guidance or the checkable constraint —
and record which one you sharpened.

**Reviewing follows use, not stock.** A body of guidance is too large to review as a whole and most
of it is never load-bearing. What a delivery run actually cites is the list worth reading; a
proposal that decided a design question is the finding, and the rest can wait.

### Verifying the machinery itself

**The checker needs a checker.** The gate is the argument for everything else, so it earns tests of
its own: fixtures where every check must refuse what it should refuse. Defects found by running
real stories cost an hour apiece; the same defects fail a fixture in milliseconds.

**A regression test that does not fail on the bug is decoration.** Put the defect back, watch the
test go red, then remove it again. A test written from the fix rather than from the failure usually
asserts the wrong thing.

**Make the orchestration testable without a model.** Give the tool invocation a seam that a test can
replace, or the loop — the part where a skipped stage or a false success hides — can only be
exercised by burning real runs.

**A verification names its own blind spots.** What it could not observe is not what it found to be
fine. A report that hides the difference invites exactly the trust it has not earned.

## Starting where you are

**From zero, in a fixed order.** A project that starts empty gets its description first — what is to
be built, the technical decisions, the designed cut — and its skeleton second, from the stack's own
generator, so the versions are the generator's and not anyone's memory. Then the repository, the
architecture's building blocks and rule suite, a formatter run once over everything, and a browser
runner wherever the product has pages — each before the first story, because a story that has to set
one of them up in passing takes a stack decision nobody asked for. The decisions those steps need and
the description does not carry — the formatter's style, the browser runner and its selector convention —
are asked together with the description, in one pass, so the setup never stops halfway with a skeleton
on disk. The proof is that the application starts, every suite is green, and the browser smoke test
goes red when the start page's title is emptied.

**Empty means green.** In a project with no backlog, no glossary and no context map, nothing above
fails on absence: each stage says which file to create, and the gate reports what it skipped and
why. The first story is written, and the process works from there.

**Brownfield stays brownfield.** The contract applies to *new* items. An existing backlog is not
migrated wholesale and existing tests are not renamed: rewriting finished work would invent intents,
goals and outcome events nobody ever stated, and every one of those epics would then fail the gate
for good reason. The gate only ever looks at the story it is called with.

**Adopt, do not migrate.** Migrating old tickets invents intent nobody stated, and stays forbidden.
Adopting describes what the system does today, with evidence, and is how a brownfield project enters the
backlog. A story with `status: adopted` is never built: its scenarios are mapped to tests that exist and
are green, a test the adoption has to write itself is shown to work by a break — a minimal change to the
production code, applied to a scratch copy, that turns exactly this test red — and a fresh judge confirms
that each test asserts its scenario. The domain the scenarios run through is adopted with them: the plan
names the invariants of every domain type they exercise, and each rule gets a unit test of its own — an
existing one, or one the adoption writes with its break — so adopted behaviour is held at the rule, not
only at the browser. Then the story is delivered like any other — `status: delivered`,
written by the gate; `adopted` was the input, "the code exists: check it, build nothing" — and a new story
can depend on it. The same path proves a story a person delivered by hand.
Two limits hold: green is weaker than red-then-green, which is why the judge reads every mapped test and a
written test needs its break; and adoption is incremental — a project adopts the part the next new story
touches, not the whole system in one run.
