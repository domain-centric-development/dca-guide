# Java Package Structure

## High-Level Structure Overview

```text
com.company.project/
│
├── {boundedcontext}/
│   │
│   ├── domain/              [CORE LAYER]
│   │                        Pure business logic with zero dependencies
│   │                        Entities, Value Objects, Aggregates, Domain Services, Domain Events
│   │
│   ├── application/         [USE CASE LAYER]
│   │                        Orchestrates domain objects and defines boundaries
│   │                        Input Ports, Output Ports, Use Cases, Commands, Queries, DTOs
│   │
│   ├── adapter/             [INFRASTRUCTURE INTERFACE LAYER]
│   │                        Connects application to external world
│   │   ├── incoming/        Controllers, Event Consumers, CLI (call Input Ports)
│   │   └── outgoing/        Repository Impl, API Clients, Publishers (implement Output Ports)
│   │
│   ├── infrastructure/      [FRAMEWORKS & DRIVERS LAYER]
│   │                        Framework-specific configuration and cross-cutting concerns
│   │                        Spring, JPA, Kafka config, Logging, Security
│   │
│   └── common/annotation/   Custom annotations only this context reads (optional)
│
├── sharedkernel/            [SHARED ACROSS ALL CONTEXTS - Keep Minimal]
│   ├── application/shared/  Application-specific ports shared by several contexts (IdentityProvider)
│   ├── domain/model/        Universal value objects (Money, Address, etc.)
│   ├── common/annotation/   Custom framework-free annotations read across contexts (see Where a custom annotation lives)
│   └── adapter/outgoing/    Shared adapters only where no library ships them (Spring: dca-spring does)
│
└── infrastructure/          [GLOBAL INFRASTRUCTURE]
                             Application-wide configuration and setup

Architectural markers (AggregateRoot, UseCase, Repository, @BoundedContext, …) are not part of
the application: they come from the dca-building-blocks dependency (see Shared Kernel Pattern).
```

## .NET Solution Structure

The same shape in C#: **one project per bounded context**, folders for the layers, PascalCase
segments. A context is declared by a marker class in its root namespace (C# has no `package-info`).

```text
src/
├── Company.Project.{Context}/        one assembly per bounded context (namespace Company.Project.{Context})
│   ├── {Context}Context.cs           [BoundedContext], [Upstream], [Partnership] — the context declaration
│   ├── Domain/                       Model/, Event/, Service/, Specification/
│   ├── Application/                  {UseCase}/ or {Feature}/{UseCase}/ — I*InputPort, *UseCase, *Command, *Result
│   │   └── Shared/                   output ports, context-wide
│   ├── Adapter/
│   │   ├── Incoming/                 Web/, Api/, Event/ (call input ports)
│   │   └── Outgoing/                 Persistence/, Event/, … (implement output ports)
│   └── Infrastructure/               DI registration: Add{Context}Context()
├── Company.Project.SharedKernel/     [SharedKernel] marker class; Domain/Model, Application/Shared, shared adapters
├── Company.Project.Infrastructure/   composition root, cross-cutting concerns
└── Company.Project.Web/              the host (ASP.NET Core); controllers live in the contexts
tests/
└── Company.Project.ArchitectureTests/   DcaArchitectureTest subclass (Debug build), all context assemblies
```

Building blocks come from `DomainCentric.BuildingBlocks`, the rules from `DomainCentric.ArchRules.Xunit`
— the same rule ids as the Java library. Every rule speaks of namespaces where the Java text says
packages; a project boundary per context is the .NET way of making the module boundary physical.

## Progressive Complexity Principle

This structure shows **ALL possible subdivisions** for a fully-featured bounded context with significant complexity. However, you should **START SIMPLE** and add structure incrementally:

**🎯 Start Minimal**
- Begin with the 4 core layers (domain, application, adapter, infrastructure) without deep nesting
- Place files directly in layer directories until organization becomes difficult
- A simple bounded context may only need 5-10 files total

**📈 Add When Needed**
- Introduce subdirectories only when you have enough files that organization provides clear benefit
- Typically: >10 files in a directory suggests subdividing
- Let pain points guide structure, not theoretical perfection

**🔄 Refactor Later**
- It's easier to add structure later than to maintain unnecessary complexity early
- Moving files into new subdirectories is a simple refactoring
- IDEs handle this automatically with refactoring tools

One exception: the domain model is cut into one package per aggregate from the first aggregate on — see
Cutting the domain model below.

**The structure below is a REFERENCE showing all options, not a prescription to use everything from day one.**

## Cutting the domain model

`domain/model/` is always cut into one sub-package per aggregate. Not from a size on: a threshold is a judgement call
two developers — or two agents — make differently, and the cut costs nothing in a small model. A model with one
aggregate has one sub-package.

```text
{context}/domain/
├── model/                     values and exceptions two or more aggregates use — the lowest common package, never a shared/ folder
│   ├── {Term}Id.java          an identity another aggregate refers to
│   ├── {aggregate}/           AGGREGATE PACKAGE: everything that serves one aggregate
│   │   ├── {Aggregate}.java               the root
│   │   ├── {Entity}.java                  its entities
│   │   ├── {Value}.java                   the values only it uses
│   │   ├── {Aggregate}Factory.java        its factory
│   │   ├── {Aggregate}{Happened}.java     the domain events it raises
│   │   ├── {Rule}Specification.java       specifications over it
│   │   └── {Aggregate}...Exception.java   its domain exceptions
│   ├── {process}/             a process manager's tracker — an aggregate when it passes the test (the usual case)
│   ├── {other-aggregate}/     one package per aggregate root
│   └── {concept}/             CONCEPT MODULE: a cluster of values no aggregate owns, named in the ubiquitous language
├── service/                   domain services — span aggregates by definition
└── readmodel/                 read models
```

There is no separate domain `event/` package: an event is a fact about one aggregate's change and sits beside the
root that raises it. What crosses the context's boundary is an integration event in the context's `events/` (or
`api/`) segment, not here.

**One package per aggregate, never one per concept cluster.** Some published samples group several aggregates that
belong to one subject in one package — a forum package holding the forum, its discussions and their posts, each an
aggregate. DCA does not: which aggregates form a "cluster" is a judgement two developers, or two agents, make
differently, while "one root, one package" has one answer. The aggregates of one subject sit side by side under
`model/` and refer to each other by identity.

### Aggregate or concept module — the test comes first

The cut starts with the question that decides between a repository and a store: **is the cluster an aggregate?**
Four criteria, all must hold:

1. **Identity** — it keeps one identity for its whole life, independent of where it lies.
2. **Lifecycle by commands** — it is created, changed or ended by operations of the domain, each a method of the root.
3. **Invariants on change** — a rule spanning its parts must hold after every change.
4. **Its own transaction** — it can be changed alone, without another aggregate in the same transaction.

A cluster that passes is an **aggregate package**: a root, a repository, its entities and the values only it uses. A
**concept module** is only for values that fail the test — a calculation's inputs and outputs, a vocabulary, a
format. Three signs that a concept module hides a missed aggregate:

- it holds state that is loaded, changed and written back as a whole — a store method that replaces a whole state is a
  repository's `save` without the aggregate;
- one concept is written through more than one port;
- the rule that must hold on a change sits in a use case instead of the model.

In a context with a lot of process state most clusters look like value modules at first; asked the four questions,
several turn out to be aggregates. Ask before you name a concept module.

### Where a type goes

| Type | Package |
|---|---|
| aggregate root | its own `model/<aggregate>/` — never two roots in one package, never a root directly in `model/` |
| entity | the package of the aggregate root that holds it |
| value only one aggregate uses | that aggregate's package |
| value or identity two or more aggregates use | `model/` itself |
| value cluster no aggregate owns (failed the test above) | `model/<concept>/`, named in the ubiquitous language |
| value every context uses | the shared kernel — rare and coordinated |
| domain exception | the package of the aggregate whose rule it names |
| domain exception two or more aggregates raise | `model/` itself, like a shared value; its base type comes from the building blocks |
| factory of one aggregate | that aggregate's package; a factory that builds from several aggregates is a domain service |
| domain event | the package of the aggregate that raises it — the aggregate whose types construct it |
| specification over one aggregate | that aggregate's package; one over two aggregates takes both and is a domain service |
| generic specification combinators (and, or, not, allOf, anyOf) | building blocks, not domain — no package of the model |
| process manager | its tracker is an aggregate of its own, `model/<process>/`, when it passes the aggregate test — identity (the process id), a lifecycle of steps, an invariant such as no step twice or no completion before the last step; a mere log of steps queried later is a store; the executive is a use case that drives it from events ([A process that spans several transactions](integration-patterns.md#a-process-that-spans-several-transactions)) |
| repository interface | an output port in `application/shared/` — not in the aggregate package |
| domain service, read model | `service/`, `readmodel/` — beside the model, they span aggregates |
| integration event | the context's `events/` (or `api/`) segment — the published contract |

One aggregate package does not use another: the other aggregate is referenced by its identity, and an identity two
aggregates need lives in `model/`. `model/` itself points down into no sub-package — a "shared" type that needs one
aggregate's type belongs to that aggregate. Domain services, read models, the application and the adapters span
aggregates and may use any of them. A read model reads an aggregate through getters that return values.

**The repository stays in the application.** Most reference implementations put the repository interface into the
aggregate's package. DCA keeps it an output port in `application/shared/`: loading and saving is what the application
asks of the outside world, and the domain model stays free of every question about storage. This is a deliberate
difference, not an oversight.

**Why.** The package shows the consistency boundary the transaction keeps: a reader finds an aggregate, its entities
and its rules in one place, and a type that two aggregates share shows itself by sitting above them. The reference
implementations DDD practitioners publish cut the same way — one package or folder per aggregate, shared values in the
common package above. Evans' modules are concepts of the language; an aggregate is the default module, a concept
module the exception for values that belong to none. A concept module that grows large and brings its own language is
a candidate for a context of its own.

### In each language

| | Java | .NET | Rust | Python |
|---|---|---|---|---|
| model level | `order/domain/model/` | `Order/Domain/Model/` (namespace `….Order.Domain.Model`) | the domain crate root (`lib.rs`) | the domain package (`order/domain/__init__.py`) |
| aggregate | `order/domain/model/order/` | `Order/Domain/Model/Orders/` | a module at the crate root: `order.rs`, a folder `order/` once it grows | a module at the domain package: `order.py`, a package `order/` once it grows |
| shared identity | `order/domain/model/OrderId.java` | `Order/Domain/Model/OrderId.cs` | at the crate root, or a concept module re-exported from it | in `__init__.py` or a concept module beside the aggregates |

Java, Rust and Python name the aggregate package in the singular (`model/order`); .NET takes the plural. Java and
Python packages are lowercase, .NET namespaces PascalCase, Rust modules snake_case. In .NET a namespace with the same
name as a type in it (`Model.Order.Order`) forces every caller outside it to qualify the type; the aggregate namespace
takes the plural (`Model.Orders`), for every aggregate alike.

In Rust and Python the domain crate or package already is the model: a separate `model` module would only add a
level. An aggregate is a module at its root — a file while it is small, a folder when its events, specifications or
factory join it; the switch changes no caller. Modules beside the aggregates that are not part of the cut (domain
services, read models) are named in the rule suite's configuration (Rust `outside-model-modules`). A project that does
keep a `model` module names it (Rust `model-module`, Python `[tool.dca] model`).

### Rules

Seven experimental rules hold the cut, by the roles and the configured model level: `DCA-TAC-028` (every root in a
package of its own below the model package), `DCA-TAC-029` (an entity in the package of the root that holds it),
`DCA-TAC-030` (no use between aggregate packages), `DCA-TAC-031` (the model package depends on no sub-package),
`DCA-TAC-032` (a domain event in the package of the aggregate whose types construct it), `DCA-TAC-033` (a
specification over one aggregate in its package) and `DCA-TAC-034` (a factory of one aggregate in its package).
Whether a concept module is a missed aggregate is a review question; no rule sees it.

## Grouping use cases into features

`withOperationContainers("usecases")` (C#: `WithOperationContainers("UseCases")`)
can declare an organisational segment such as `application/usecases/<usecase>`.
Configured segments do not contribute to flat/grouped depth; the operation class's
marker or suffix determines the root. Supporting subfolders are allowed. A context
mixing flat and feature-grouped operations remains invalid after normalization.

DCA has three scales below the system: the **bounded context**, the **layer**, and the **use case**. When the
application layer of one context grows — a dozen use-case packages in one flat list — a fourth, optional scale
fills the gap between layer and use case: the **feature**.

```text
system -> bounded context -> layer -> feature -> use case
```

A *feature* is a domain-named group of related use cases inside one bounded context. It is a navigation and
cohesion boundary and nothing more: not a layer, not a module, not an aggregate owner, not a deployment unit.

The two canonical forms of the application layer — and the only two — are:

```text
application/{usecase}/              # flat: a small context
application/{feature}/{usecase}/    # grouped: cohesive clusters have emerged
```

Which of the two a context uses is its own choice until the project decides it for all of them: a project that
wants every use case in a feature from the first one — so the structure never has to be redrawn — says so in the
rule suite's configuration, and DCA-USE-014 then refuses a use case outside a feature (or, said the other way, one
inside a feature). Without that line the rule asks only for one depth per context.

A context that has grown into features:

```text
checkout/
├── domain/                              # concepts owned by the whole context — never mirrored by feature
│   ├── model/                           # one package per aggregate, events beside their aggregate
│   ├── service/
│   └── readmodel/
├── application/
│   ├── session/                         # feature
│   │   ├── startcheckout/               # use case — input port, implementation, command/query, result
│   │   ├── getactivecheckoutsession/
│   │   ├── getcheckoutsession/
│   │   └── getconfirmedcheckoutsession/
│   ├── checkoutcompletion/              # feature — a term of the ubiquitous language, not UI jargon
│   │   ├── submitbuyerinfo/
│   │   ├── getshippingoptions/
│   │   ├── submitdelivery/
│   │   ├── getpaymentproviders/
│   │   ├── submitpayment/
│   │   └── confirmcheckout/
│   ├── cartsync/
│   │   └── synccheckoutwithcart/
│   └── shared/                          # context-wide output ports and the failures they declare
├── adapter/
│   ├── incoming/
│   │   ├── web/{session,checkoutcompletion}/   # protocol first, feature below it
│   │   └── event/cartsync/
│   └── outgoing/{persistence,payment,cart,product,event}/   # by technology or partner, as before
├── api/
├── events/
└── infrastructure/
```

**The eight rules of the feature scale:**

1. **Flat first.** A small context keeps `application/{usecase}/`. Add the feature level when cohesive clusters
   have emerged and the flat list has become hard to navigate. The "about ten entries" guidance above is a prompt
   to *evaluate* grouping, not a numeric law.
2. **Feature names come from the ubiquitous language**, lowercase: `cartrecovery`, `checkoutcompletion`,
   `session`. Never technical buckets (`commands`, `queries`, `handlers`, `services`, `utils`) and never delivery
   mechanisms (`web`, `api`).
3. **The use case stays the smallest application unit.** Its input port, implementation, command or query,
   result and any use-case-specific output port stay together in the use-case package.
4. **`application/shared` stays context-wide.** Repository and Store interfaces continue to live there
   (`DCA-TAC-014`, `DCA-TAC-019`); there is no `application/{feature}/shared`. A port used by one use case stays
   with that use case, a port used by several belongs in `application/shared` (`DCA-USE-023`, experimental: a
   port declared in one use case's package that another use case uses is reported). The same applies to a use-case
   exception: it stays with its use case, and moves to `application/shared` when several use cases raise it. An
   output-port exception sits beside the port that declares it. In a context that returns its refusals, an expected refusal has no file of its own: it is a
   case nested in its use case's result.
5. **The domain is organised by concept, not mirrored by feature.** Aggregates and value objects belong to the
   bounded context and may serve several features — a feature owns no aggregate.
6. **Incoming adapters mirror the features *below* their protocol:** `adapter/incoming/web/{feature}`,
   `adapter/incoming/event/{feature}`. The protocol segment stays first, so the adapter vocabulary and its rules
   (`DCA-NAM-011`) keep working. Once the application is grouped, the incoming adapter is cut the same way: one
   controller changes through the use cases of one feature, and a controller that drives the commands of two
   features is cut along them — it would otherwise grow with every use case of both. Reading a neighbouring
   feature's query (the session a step page belongs to) is no reason to cut. Outgoing adapters stay organised by
   technology or partner.

   **Both sides name the counterpart — they differ in what the counterpart is.** Incoming, it is the channel the
   traffic arrives on: `web`, `api`, `event`, `mcp`. One segment per *client implementation*, so when a context
   consumes from two sources that are genuinely different code — a broker topic and a cloud queue, two upstreams
   with their own deserialisation, authentication and retry semantics — they are siblings at that level
   (`adapter/incoming/kafka/`, `adapter/incoming/sqs/`), not two folders under one `event/`. Features stay below
   them. Outgoing, the counterpart is who the adapter talks to: `persistence`, `payment`, `product`, `messaging`.

   The asymmetry is worth keeping in view when reading these trees. An incoming adapter is a client: it receives,
   translates through the anti-corruption layer, calls an input port, and stores nothing. The outgoing side is
   where the machinery accumulates — the relay that drains the outbox, the retries, the transport — which is why a
   single outgoing segment often holds far more than its incoming counterpart, against one published contract.
7. **One form per context.** Within one context, use cases are either all flat or all grouped once a migration is
   complete; a lasting mixture leaves the reader guessing whether a direct child of `application/` is a feature,
   a use case or a leftover. A short-lived mixed state during one refactoring is fine — move one whole context
   atomically. `DCA-USE-014` checks this; `DCA-CYC-005` keeps the feature (or, in a flat context, use-case)
   packages free of cycles — a one-directional dependency between two features is allowed.
8. **A vertical slice is not a feature.** `{context}/{feature}/{domain,application,adapter}` puts a layer segment
   below the feature, so the structural module discovery rightly treats every slice as a module of its own and the
   isolation rules demand communication through `api`/`events`. If that boundary is what you want, model it as a
   module and ask whether it is a separate bounded context. Do not weaken the isolation rules to let a shared
   aggregate span such slices.

A feature relieves *package pressure*. It is not evidence against splitting a context: when language, model or
team ownership have diverged, split the context — grouping use cases does not resolve that.

**A feature is a term before it is a package.** The people who own the context name it — it has a glossary entry of its
own (`Type: Feature`), and where a project keeps a living spec of what holds, the feature groups that too, one folder
per feature. The code may mirror it as `application/{feature}/`, and where it does, the package carries exactly the
feature's name. A context names its features whether or not its code is grouped yet: the language comes first, the
packages follow when the use cases have grown.

---

## Detailed Structure with All Subdivisions

```text
com.company.project
│
├── order/ (bounded context)
│   ├── domain/
│   │   ├── model/
│   │   │   ├── OrderId.java (Value Object — an identity two aggregates use)
│   │   │   ├── order/ (aggregate package)
│   │   │   │   ├── Order.java (Aggregate Root)
│   │   │   │   ├── OrderLine.java (Entity)
│   │   │   │   ├── OrderStatus.java (Value Object/Enum)
│   │   │   │   ├── OrderCreated.java (Domain Event — raised by Order, beside it)
│   │   │   │   ├── OrderCancelled.java (Domain Event)
│   │   │   │   └── OrderAlreadyShippedException.java (Domain Exception — beside its aggregate, no exception/ package)
│   │   │   └── returnrequest/ (aggregate package)
│   │   │       └── ReturnRequest.java (Aggregate Root — refers to the order by OrderId)
│   │   └── service/
│   │       └── PricingService.java (Domain Service)
│   │
│   ├── application/ (use-case focused - each use case self-contained)
│   │   ├── createorder/ (use case folder - lowercase, contains ALL related files)
│   │   │   ├── CreateOrderInputPort.java
│   │   │   │   interface CreateOrderInputPort extends UseCase<CreateOrderCommand, CreateOrderResult> {}
│   │   │   ├── CreateOrderUseCase.java
│   │   │   │   @Service class CreateOrderUseCase implements CreateOrderInputPort { }
│   │   │   ├── CreateOrderCommand.java
│   │   │   ├── CreateOrderResult.java (returning context: sealed, Created | CustomerNotActive)
│   │   │   └── CustomerNotActiveException.java (throwing context: Use-Case Exception, plain CreateOrderResult)
│   │   │
│   │   ├── findorder/ (use case folder - lowercase, contains ALL related files)
│   │   │   ├── FindOrderInputPort.java
│   │   │   │   interface FindOrderInputPort extends UseCase<OrderQuery, OrderResult> {}
│   │   │   ├── FindOrderUseCase.java
│   │   │   │   @Service class FindOrderUseCase implements FindOrderInputPort { }
│   │   │   ├── OrderQuery.java
│   │   │   └── OrderResult.java
│   │   │
│   │   ├── cancelorder/ (use case folder - lowercase, contains ALL related files)
│   │   │   ├── CancelOrderInputPort.java
│   │   │   │   interface CancelOrderInputPort extends UseCase<CancelOrderCommand, CancelOrderResult> {}
│   │   │   ├── CancelOrderUseCase.java
│   │   │   │   @Service class CancelOrderUseCase implements CancelOrderInputPort { }
│   │   │   ├── CancelOrderCommand.java
│   │   │   └── CancelOrderResult.java
│   │   │
│   │   ├── updateorder/ (use case folder - lowercase, contains ALL related files)
│   │   │   ├── UpdateOrderInputPort.java
│   │   │   │   interface UpdateOrderInputPort extends UseCase<UpdateOrderCommand, UpdateOrderResult> {}
│   │   │   ├── UpdateOrderUseCase.java
│   │   │   │   @Service class UpdateOrderUseCase implements UpdateOrderInputPort { }
│   │   │   ├── UpdateOrderCommand.java
│   │   │   └── UpdateOrderResult.java
│   │   │
│   │   └── shared/ (SHARED OUTPUT PORTS - infrastructure dependencies)
│   │       ├── DuplicateOrderNumberException.java (Output-Port Exception - declared by the repository, thrown by its adapter, caught by the use case)
│   │       ├── OrderRepository.java (Output Port)
│   │       ├── PaymentGateway.java (Output Port)
│   │       ├── InventoryService.java (Output Port)
│   │       └── DomainEventPublisher.java (Output Port)
│   │
│   ├── adapter/
│   │   ├── incoming/ (INCOMING ADAPTERS - call input ports)
│   │   │   ├── web/
│   │   │   │   ├── OrderPageController.java
│   │   │   │   ├── dto/
│   │   │   │   │   ├── CreateOrderWebRequest.java
│   │   │   │   │   └── OrderWebResponse.java
│   │   │   │   └── mapper/
│   │   │   │       └── OrderWebMapper.java
│   │   │   ├── api/
│   │   │   │   └── OrderRestController.java
│   │   │   ├── event/
│   │   │   │   ├── OrderEventConsumer.java
│   │   │   │   ├── dto/
│   │   │   │   │   └── ExternalOrderEvent.java
│   │   │   │   └── acl/
│   │   │   │       └── ExternalEventToCommandMapper.java
│   │   │   └── mcp/
│   │   │       └── OrderMcpToolProvider.java (Model Context Protocol)
│   │   │
│   │   └── outgoing/ (OUTGOING ADAPTERS - implement output ports)
│   │       ├── persistence/
│   │       │   ├── JdbcOrderRepository.java (implements OrderRepository)
│   │       │   └── SampleDataInitializer.java (Optional: for demo data)
│   │       │   # Note: an InMemoryOrderRepository that stores copies is a test fake, in the test sources
│   │       ├── payment/
│   │       │   ├── PaymentGatewayAdapter.java (implements PaymentGateway)
│   │       │   └── dto/
│   │       │       └── PaymentRequest.java
│   │       ├── inventory/
│   │       │   └── InventoryServiceAdapter.java (implements InventoryService)
│   │       └── event/ (translator: domain event → integration event, and its publication)
│   │           ├── DomainEventPublisherAdapter.java (implements DomainEventPublisher)
│   │           └── OrderEventMapper.java
│   │
│   └── events/ (PUBLISHED CONTRACT - integration events other contexts consume)
│       ├── OrderCreatedEvent.java (Integration Event)
│       └── OrderCancelledEvent.java (Integration Event)
│
├── customer/ (bounded context)
│   ├── domain/
│   ├── application/
│   │   ├── registercustomer/
│   │   │   ├── RegisterCustomerInputPort.java
│   │   │   ├── RegisterCustomerUseCase.java
│   │   │   ├── RegisterCustomerCommand.java
│   │   │   └── RegisterCustomerResult.java
│   │   ├── updatecustomer/
│   │   │   ├── UpdateCustomerInputPort.java
│   │   │   ├── UpdateCustomerUseCase.java
│   │   │   ├── UpdateCustomerCommand.java
│   │   │   └── UpdateCustomerResult.java
│   │   ├── findcustomer/
│   │   │   ├── FindCustomerInputPort.java
│   │   │   ├── FindCustomerUseCase.java
│   │   │   ├── CustomerQuery.java
│   │   │   └── CustomerResult.java
│   │   └── shared/
│   │       ├── CustomerRepository.java
│   │       └── EmailService.java
│   └── adapter/
│       ├── incoming/
│       └── outgoing/
│
├── inventory/ (bounded context)
│   ├── domain/
│   ├── application/
│   │   ├── reservestock/
│   │   │   ├── ReserveStockInputPort.java
│   │   │   ├── ReserveStockUseCase.java
│   │   │   ├── ReserveStockCommand.java
│   │   │   └── ReserveStockResult.java
│   │   ├── releasestock/
│   │   │   ├── ReleaseStockInputPort.java
│   │   │   ├── ReleaseStockUseCase.java
│   │   │   ├── ReleaseStockCommand.java
│   │   │   └── ReleaseStockResult.java
│   │   ├── checkavailability/
│   │   │   ├── CheckAvailabilityInputPort.java
│   │   │   ├── CheckAvailabilityUseCase.java
│   │   │   ├── AvailabilityQuery.java
│   │   │   └── AvailabilityResult.java
│   │   └── shared/
│   │       └── StockRepository.java
│   └── adapter/
│       ├── incoming/
│       └── outgoing/
│
├── sharedkernel/ (Shared across ALL bounded contexts - keep minimal)
│   │   #  Markers, port interfaces and TransactionBoundary are NOT here — they come from the
│   │   #  dca-building-blocks dependency (dev.domaincentric.dca.buildingblocks.ddd.tactical,
│   │   #  .ddd.strategic, .hexagonal.port.in/.out, .application). Only application-specific code:
│   ├── application/
│   │   └── shared/
│   │       └── IdentityProvider.java   #  project-specific shared port: extends OutputPort
│   │   #  DomainEventPublisher / TransactionBoundary implementations: dca-spring (auto-configured);
│   │   #  a non-Spring application writes them under adapter/outgoing/event and infrastructure/transaction
│   ├── domain/
│   │   ├── model/ (Universal value objects)
│   │   │   ├── Money.java
│   │   │   ├── Price.java
│   │   │   ├── ProductId.java  #  Shared product identifier
│   │   │   └── UserId.java     #  Shared user identifier
│   │   #  Specification combinators (and, or, not, allOf, anyOf): dca-building-blocks, beside Specification<T>
│   └── common/
│       └── annotation/ (Custom framework-free annotations read across contexts, e.g. AsyncInitialize.java)
│
└── infrastructure/ (cross-cutting concerns)
    ├── configuration/
    │   ├── SpringBootApplication.java
    │   ├── DependencyInjectionConfig.java
    │   ├── WebConfig.java
    │   ├── SecurityConfig.java
    │   └── JpaConfig.java
    ├── persistence/
    │   └── DatabaseMigration.java
    ├── messaging/
    │   └── KafkaConfig.java
    └── monitoring/
        ├── LoggingConfig.java
        └── MetricsConfig.java
```

---

## Structure Evolution Example: From Startup to Maturity

This example shows how a bounded context's structure naturally evolves as complexity grows. For detailed progressive complexity guidelines, see the original structure above.

---

**Use Case Organization - Self-Contained Pattern:**

```text
APPLICATION LAYER
├── createorder/                   (USE CASE - All related files together)
│   ├── CreateOrderInputPort.java      # Input Port Interface
│   │   interface CreateOrderInputPort extends UseCase<CreateOrderCommand, CreateOrderResult>
│   ├── CreateOrderUseCase.java        # Use Case Implementation
│   │   @Service class CreateOrderUseCase implements CreateOrderInputPort
│   ├── CreateOrderCommand.java        # Input Model (Command for writes)
│   └── CreateOrderResult.java       # Output Model
│
├── findorder/                     (USE CASE - All related files together)
│   ├── FindOrderInputPort.java        # Input Port Interface
│   ├── FindOrderUseCase.java          # Use Case Implementation
│   ├── OrderQuery.java                # Input Model (Query for reads)
│   └── OrderResult.java             # Output Model
│
├── cancelorder/                   (USE CASE - All related files together)
│   ├── CancelOrderInputPort.java      # Input Port Interface
│   ├── CancelOrderUseCase.java        # Use Case Implementation
│   ├── CancelOrderCommand.java        # Input Model
│   └── CancelOrderResult.java       # Output Model
│
└── shared/                        (SHARED OUTPUT PORTS)
    ├── OrderRepository.java           # Output Port (used by multiple use cases)
    ├── PaymentGateway.java            # Output Port
    ├── InventoryService.java          # Output Port
    └── DomainEventPublisher.java      # Output Port
```

**Key Principles:**

1. **Each use case is self-contained** in its own folder with ALL related files
2. **InputPort interface** lives WITH the use case, not in a separate port/in/ directory
3. **UseCase implementation** lives WITH the InputPort in the same folder
4. **Command/Query and Result** models live WITH the use case
5. **Output Ports** (repositories, gateways) are shared across use cases in `shared/` directory

**Naming Convention:**
- **Use Case Folders**: lowercase (e.g., `createorder`, `findorder`, `cancelorder`)
- **Input Ports**: `*InputPort extends UseCase<INPUT, OUTPUT>` (e.g., `CreateOrderInputPort extends UseCase<CreateOrderCommand, CreateOrderResult>`)
- **Output Ports**: Domain-specific names (e.g., `OrderRepository`, `PaymentGateway`, `DomainEventPublisher`)
- **Use Case Implementation**: `*UseCase implements *InputPort` (e.g., `CreateOrderUseCase implements CreateOrderInputPort`)
- **Commands**: `*Command` (e.g., `CreateOrderCommand`)
- **Queries**: `*Query` (e.g., `OrderQuery`)
- **Results**: `*Result` (e.g., `CreateOrderResult`) — top level only; part records nested in the result are named by content (`CartItemSummary`, `LineItemData`, `ProfileView`), never `*Result`
- **Failures**: a domain exception extends `DomainException`, a use-case exception `UseCaseException`, a failure an output port declares `OutputPortException` — never `PortException` or `InputPortException` directly; the name is the broken rule, the suffix the project's (`Exception` by default)
- **Result cases** (a context that returns its refusals): nested in a sealed `*Result` — the success case named for what happened (`Created`, `Cancelled`), each refusal named after the refusal (`CustomerNotActive`, `OrderNotFound`) and marked `Refusal`; no `Exception` suffix and no `*Exception` file for an expected refusal. A context that throws names the same refusal `CustomerNotActiveException`
- **Assemblers**: `*Assembler` when result assembly outgrows a static factory or is shared by several use cases (e.g., `ProductArticleAssembler` in `application/shared`) — never `*Mapper`, `*Converter` or `*Helper` in the application layer
- **Adapters**: `*Adapter` or specific suffixes (e.g., `JdbcOrderRepository`, `OrderPageController`, `OrderMcpToolProvider`)
- **Host-language spelling**: marker and port names follow the host language's convention — Java `AggregateRoot`, `UseCase<I, O>`, `OrderRepository`; C# `IAggregateRoot`, `IUseCase<TIn, TOut>`, `IOrderRepository` with `ExecuteAsync`/`FindByIdAsync`. The roles, folders and rule ids are the same; see [Language Mappings](../topics/language-mappings.md)

**Benefits:**
- ✅ **High Cohesion** - All files for one use case are together
- ✅ **Single Responsibility** - One folder = one business operation
- ✅ **Easy Navigation** - Find everything related to a use case in one place
- ✅ **Better Scalability** - Structure grows linearly with use cases
- ✅ **Minimal Coupling** - Use cases are independent, share only via output ports
- ✅ **Clear Dependencies** - Use case depends on domain + application output ports (local or shared)
- ✅ **Adapters clearly separated** - `adapter/incoming` and `adapter/outgoing`
- ✅ **Self-documenting** - Folder name = business operation name
- ✅ **Team-friendly** - Different developers can work on different use cases independently

**When the flat list outgrows itself — features:**

```text
APPLICATION LAYER (grouped form)
├── ordering/                      (FEATURE - a term of the ubiquitous language)
│   ├── createorder/                   # use case, unchanged inside
│   ├── updateorder/
│   └── cancelorder/
├── fulfilment/                    (FEATURE)
│   ├── shiporder/
│   └── trackshipment/
├── reporting/                     (FEATURE)
│   └── findorder/
└── shared/                        (CONTEXT-WIDE OUTPUT PORTS - not per feature)
    ├── OrderRepository.java
    └── PaymentGateway.java
```

The use-case packages are untouched by the move — only their parent changes. The domain layer is not
mirrored: `Order` serves `ordering`, `fulfilment` and `reporting` alike. See
[Grouping use cases into features](#grouping-use-cases-into-features) for the rules.


Repository and Store interfaces may live in the use-case package that alone needs
them; move reused ports into `application/shared`. A `*Response` belongs to an
adapter, incoming or outgoing: a provider response is an outgoing adapter model.

## Where a custom annotation lives

A custom annotation is neither a framework annotation nor infrastructure code: it is technical
metadata, like `@Nullable`. It has three possible homes, and the question that decides between them
is *who needs to read it*.

| | Infrastructure only | Shared kernel | One context |
|---|---|---|---|
| Application layer uses it | no | yes | yes, within that context |
| Several contexts use it | — | yes | no |
| Framework-independent | less so | yes | yes |
| Package | `infrastructure/annotation/` | `sharedkernel/common/annotation/` | `{context}/common/annotation/` |
| Example | `@Internal` | `@AsyncInitialize` | `@ProductLifecycle` |

**Shared kernel** when the annotation is framework-agnostic, carries no business rule and is read
across contexts and layers. The processor that acts on it is a different matter: it belongs to
infrastructure, because it is framework wiring.

**One context** when only that context's language contains the concept.

**Infrastructure only** when adapters and configuration are the sole readers. Note the limit this
imposes: the application layer may not depend on infrastructure, so an annotation placed there can
never be used on a use case.
