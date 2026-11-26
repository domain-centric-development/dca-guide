# Strategic Architecture

- **Context Map** - Relationships between bounded contexts
- **Anti-Corruption Layer** - Protection from external models
- **Shared Kernel** - Shared code between contexts (see detailed structure below)
- **Open Host Service** - Published integration API
- **Published Language** - Well-documented shared protocol

Where the boundaries between contexts go, and how to find them by event storming, is in
[Finding the bounded contexts](../process/finding-contexts.md).

## Shared Kernel Pattern (Strategic DDD)

The **Shared Kernel** contains code shared across ALL bounded contexts within your application. It should be kept minimal and requires coordination between teams.

**The building blocks are a dependency, not shared-kernel code.** The architectural markers — tactical
DDD interfaces, strategic annotations and the port hierarchy — are generic: they assign a role and carry
no business method. They ship as a published library, and the shared kernel of an application holds only
what is specific to *that* application:

```kotlin
// build.gradle.kts
dependencies {
    implementation("dev.domaincentric:dca-building-blocks:0.4.0")     // markers, ports, TransactionBoundary
    testImplementation("dev.domaincentric:dca-archunit:0.13.0")        // the rules that select on them
}
```

```xml
<!-- pom.xml -->
<dependency>
  <groupId>dev.domaincentric</groupId>
  <artifactId>dca-building-blocks</artifactId>
  <version>0.4.0</version>
</dependency>
```

```text
dotnet add package DomainCentric.BuildingBlocks            # .NET twin: I-prefixed interfaces, attributes, async ports
dotnet add package DomainCentric.ArchRules.Xunit           # same rule ids, xUnit base class
```

What the library defines, by package (Java) and namespace (.NET):

```text
dev.domaincentric.dca.buildingblocks            DomainCentric.BuildingBlocks
├── ddd.tactical                                ├── Ddd.Tactical
│   Id, Entity, Value, AggregateRoot,           │   IId, IEntity, IValue, IAggregateRoot,
│   BaseAggregateRoot, DomainEvent,             │   AggregateRootBase, IDomainEvent,
│   IntegrationEvent, @IntegrationEventType,    │   IIntegrationEvent, [IntegrationEventType],
│   DomainService, DomainGateway, Factory,      │   IDomainService, IDomainGateway, IFactory,
│   Specification                               │   ISpecification<T>
├── ddd.strategic                               ├── Ddd.Strategic
│   @BoundedContext (on package-info)           │   [BoundedContext] (on a context marker class)
├── ddd.strategic.relationships                 ├── Ddd.Strategic.Relationships
│   @SharedKernel, @OpenHostService, @Upstream, │   [SharedKernel], [OpenHostService], [Upstream],
│   @ExternalUpstream, @Partnership             │   [ExternalUpstream], [Partnership]
├── hexagonal.port.in                           ├── Hexagonal.Ports.In
│   InputPort, UseCase<INPUT, OUTPUT>           │   IInputPort, IUseCase<TInput, TOutput>
├── hexagonal.port.out                          ├── Hexagonal.Ports.Out
│   OutputPort, Repository<T, ID>, Store,       │   IOutputPort, IRepository<T, TId>, IStore,
│   DomainEventPublisher,                       │   IDomainEventPublisher,
│   IntegrationEventPublisher                   │   IIntegrationEventPublisher
└── application                                 └── Application.Transactions
    TransactionBoundary (execution abstraction,     ITransactionBoundary
    not a port)
```

The rest of this guide names the Java types; the .NET names follow the host language's convention
(`I` prefix, attributes, `Async` suffix) — see [Language Mappings](../topics/language-mappings.md).

**What belongs in it, and what does not.** A shared kernel is the code several contexts *share* —
value objects every context has (`Money`, an id type), a port more than one context needs, markers a
project defines for itself because the library has none. It is a coupling, so avoid it where you can:
two contexts that each own their version stay independent. But the moment the alternative is copying
the code and keeping the copies in sync by hand, the copy is the worse coupling — an invisible one —
and the code belongs here. The same test decides for adapters and infrastructure: a shared outbox or
event dispatcher belongs in the shared kernel when several contexts use it and none of them owns it.
When one context is responsible for it, it stays in that context.

**Structure of the application's shared kernel:**
```text
sharedkernel/                      # @SharedKernel on package-info.java
├── application/
│   └── shared/                    # Application-specific ports shared by several contexts
│       └── IdentityProvider.java  # e.g. current caller's identity — NOT a generic marker
│
├── domain/
│   ├── model/                     # Universal Value Objects
│   │   ├── Money.java             # Universal money type
│   │   ├── Price.java             # Common price value object
│   │   ├── ProductId.java         # Shared product identifier
│   │   └── UserId.java            # Shared user identifier
│   └── specification/             # Specification Pattern Implementation
│       ├── CompositeSpecification.java
│       ├── AndSpecification.java
│       ├── OrSpecification.java
│       ├── NotSpecification.java
│       └── SpecificationVisitor.java
│
└── (no adapters: the DomainEventPublisher and TransactionBoundary implementations
     come from the dca-spring dependency — see below)
```

**The runtime adapters are a dependency too.** The two ports that every use case needs at runtime —
`DomainEventPublisher` and `TransactionBoundary` — have Spring implementations in
`dev.domaincentric:dca-spring`: `SpringDomainEventPublisher` (over `ApplicationEventPublisher`, dispatch
first, clear afterwards) and `SpringTransactionBoundary` (over `TransactionTemplate`, `REQUIRED`
propagation, nested failures mark the transaction rollback-only), plus an `InMemoryTransactionBoundary`
for tests. A Spring Boot application needs nothing but the dependency: the auto-configuration registers
both beans, the boundary once a `PlatformTransactionManager` exists, and backs off where the application
defines a port itself. An application on another framework writes the two classes in its shared kernel
(`sharedkernel/adapter/outgoing/event/`, `sharedkernel/infrastructure/transaction/`).

```kotlin
implementation("dev.domaincentric:dca-spring:0.3.0")
```

> **The silent failure this guards.** `spring-boot-starter` and `spring-modulith-starter-core` bring no
> transaction manager and not even Boot's `TransactionAutoConfiguration` (it lives in
> `spring-boot-transaction`). In that in-memory starting configuration `@Transactional` compiles and does
> nothing: no proxy, no transaction, and every `@TransactionalEventListener` / `@ApplicationModuleListener`
> is skipped without a log line — while the rules stay green. Until a database arrives, add
> `spring-boot-transaction`, a small `PlatformTransactionManager` bean of your own (deliberately visible
> code, not a library class) and `spring-modulith-events-api` for the listener annotation itself.

**Port Interface Hierarchy** (defined by the library):
```mermaid
classDiagram
    direction LR
    class InputPort { <<marker>> }
    class UseCase~INPUT, OUTPUT~ { execute(INPUT) OUTPUT }
    class OrderInputPort["*InputPort"] { <<your context>> }
    InputPort <|-- UseCase~INPUT, OUTPUT~
    UseCase~INPUT, OUTPUT~ <|-- OrderInputPort

    class OutputPort { <<marker>> }
    class Repository~T, ID~ { findById(ID) T~Optional~ }
    class Store { <<marker>> }
    class DomainEventPublisher { <<marker>> }
    class IntegrationEventPublisher { <<marker>> }
    OutputPort <|-- Repository~T, ID~
    OutputPort <|-- Store
    OutputPort <|-- DomainEventPublisher
    OutputPort <|-- IntegrationEventPublisher
```

`InputPort` and `UseCase` live in `hexagonal.port.in`, the output side in
`hexagonal.port.out`. Only the last box on the input side is yours: a context declares
`*InputPort extends UseCase<Command, Result>` and implements it with its use case.

Only *generic* contracts are building blocks: interfaces that assign an architectural role and
carry no business methods. A port with domain-specific methods — even one that several bounded
contexts share — is an **application-specific shared port** and belongs in
`sharedkernel/application/shared/`, mirroring the `application/shared/` convention each bounded
context uses for its own ports. The rules and the tooling select on the library's types, so this
separation keeps project concepts out of the reusable building-block set — and a new generic marker
is a contribution to the library, not a file in your shared kernel.

**Example — an application-specific shared port (Identity):**
```java
// In sharedkernel/application/shared/IdentityProvider.java — project-specific, not a marker
public interface IdentityProvider extends OutputPort {
    Identity getCurrentIdentity();

    // Nested interface - contract for identity
    interface Identity {
        UserId userId();
        IdentityType type();
        Optional<String> email();
        Set<String> roles();
        default boolean isAnonymous() { return type().isAnonymous(); }
        default boolean isRegistered() { return type().isRegistered(); }
    }

    // Nested interface - extensible identity type
    interface IdentityType {
        String name();
        boolean isAnonymous();
        boolean isRegistered();
    }
}

// In the owning context's adapter/outgoing/security/ - PROJECT-SPECIFIC implementations
public enum JwtIdentityType implements IdentityProvider.IdentityType {
    ANONYMOUS, REGISTERED, SERVICE_ACCOUNT;  // Extensible per project
}

public record JwtIdentity(...) implements IdentityProvider.Identity { ... }
```

**Why the identity port is not a building block.** Its contract returns `UserId` — a value object of
*this* project's shared kernel — and its `IdentityType` encodes *this* shop's two-cookie design (anonymous
visitor vs. registered customer). A reusable marker must carry neither, and a marker only earns its place
once a rule selects on it; every rule about identity that exists today ("the domain never reads the
caller") works over the layer packages alone. So the port is written per project, following the cut below.

**How to cut the identity port:**

1. **One output port, in the shared kernel's `application/shared/`** (or in a single context's
   `application/shared/` if only that context needs it). It extends `OutputPort`, returns an `Identity`
   made of the project's own types, and knows nothing about tokens, cookies or headers.
2. **The implementation is an outgoing adapter of the context that owns authentication** — it reads the
   security context the framework populated (`adapter/outgoing/security/`). Incoming adapters and use cases
   see only the port.
3. **The authentication filter enriches, it never gates.** It attaches an identity or nothing and lets the
   request proceed; every request has an identity (an anonymous visitor is one). Blanket
   "must be authenticated" rules at the token boundary are not where authorization lives.
4. **Ownership goes into the command.** A use case that acts on somebody's resource takes the caller as a
   field — `GetCartByIdQuery(cartId, customerId)`, `StartCheckoutCommand(cartId, customerId)` — and asks the
   repository a *scoped* question (`findByIdForCustomer(cartId, customerId)`) instead of loading by id and
   comparing afterwards. The incoming adapter resolves the caller through the port and fills the field; the
   use case never calls the identity port to find out on whose behalf it runs.
5. **A claims-only gate may stay in the adapter, declared not coded.** "Does this token carry the staff
   role?" reads nothing but the caller's claims and is a property of the *exposure*, so the route may carry
   it — as the framework's annotation, so the framework picks the status code. Anything that needs the
   resource — is this cart theirs — is a property of the *operation* and belongs to the use case, through
   the command field of step 4.
6. **The domain never sees the caller.** No `User` parameter on an aggregate method, no role check in a
   value object; `cart.checkout()` protects *its* invariants (not empty, not already completed), the use
   case has already answered *who may*.
7. **A use case without a caller says so.** An event consumer completing a cart after a confirmed checkout
   acts on nobody's behalf; leave its command unscoped and document why, or the next reader "fixes" it.

Refusals are decided in the use case and *rendered* in the adapter: whether a stranger's cart answers
`403` or `404` is a protocol choice (a `403` confirms the id exists), and the REST resource makes it.

A refusal also has to say the true thing about the caller. A caller who has not authenticated is
*challenged* — `401`, with the scheme they should use — and a caller who authenticated but lacks the role is
*forbidden* — `403`. That only works if an anonymous visitor is not authenticated: an authentication filter
that enriches every request with an identity must mark the visitor's principal as anonymous, or the
framework sees an authenticated caller everywhere and every refusal collapses into `403`. The identity still
travels to the use cases — it carries the visitor's cart — only the security context stops claiming they
logged in.

- **InputPort** - Marker interface for all entry points to the application (called by driving adapters)
- **OutputPort** - Marker interface for all dependencies the application needs (implemented by driven adapters)
- **UseCase<INPUT, OUTPUT>** - Specific input port type with Command/Query → Result pattern
- **Repository<T, ID>** - Collection-like output port for Aggregate Roots (one-per-aggregate)
- **Store** - Output port for operational data without aggregate lifecycle (Value Objects, Events, technical state)

## What belongs in the shared kernel

**What Belongs in Shared Kernel:**

✅ **Include:**
- **Universal value objects** used by multiple contexts (Money, Price, shared IDs)
- **Application-specific shared ports** with identical meaning in every context (an `IdentityProvider`)
- **Shared adapters** that implement a library port once for the whole application — on Spring these come from `dca-spring` (`SpringDomainEventPublisher`, `SpringTransactionBoundary`); other frameworks write them here
- **Specification pattern implementations** (CompositeSpecification, And/Or/Not specifications)
- **Cross-cutting domain concepts** that have identical meaning everywhere

📦 **Comes from the dependency, not written here:**
- **DDD marker interfaces** (Entity, AggregateRoot, Value, DomainEvent, …) and **strategic annotations**
- **Base port interfaces** (`UseCase<INPUT, OUTPUT>`, `Repository`, `Store`, `DomainEventPublisher`) and `TransactionBoundary`

❌ **Exclude:**
- **Aggregates** - These belong to specific bounded contexts
- **Business logic** - Should live in context-specific domain layers
- **Context-specific value objects** - Only truly universal ones belong here
- **Use case implementations** - Belong to specific contexts
- **Context-specific adapters** - An adapter one context owns stays in that context

**Guidelines:**
- Keep the Shared Kernel **as small as possible**
- Changes to Shared Kernel affect all contexts - coordinate carefully
- Only include code that has **identical meaning** across all contexts
- When in doubt, duplicate rather than share
- Use versioning if Shared Kernel becomes a separate module

**Every shared type has an owner.** One team, or one named person, owns each type in the shared kernel and decides
its changes; the contexts that use it are told before a change lands, not after. Without an owner, every context
changes `Money` for its own need, and the shared meaning is gone. The owner keeps changes compatible: a new field
gets a default, a new method leaves the old one in place until every context has moved, and a change of meaning — an
amount in cents instead of units — is a new type, not an edit of the old one. A type that cannot be kept compatible
this way is no longer shared; each context takes its own copy.

**Several teams: a module of its own.** In one application with one team, the shared kernel is a package next to the
contexts and changes with them in one commit. When several teams own the contexts, the shared kernel moves into a
module or artifact of its own with a version: each context names the version it uses and moves to the next one on its
own schedule, and a breaking change is a new major version. The package layout inside stays the same.

**Its words are written once, like a context's.** The shared kernel has a glossary of its own beside the contexts'
(`spec/shared-kernel/glossary.md` where the description keeps its spec), in the same form — each term with its type,
its definition and, for an id, whose identity it is. It is not a context: it has no subdomain, no features and no
scenarios of its own. A context's glossary names a shared term where the context uses it — an aggregate's
`**Identity:**` line names its shared id — and does not define it again.

**Decision Tree: Should This Go in Shared Kernel?**
```mermaid
flowchart TD
    START(["I have code that might be shared"]) --> Q1{"Used by two or more<br>bounded contexts?"}
    Q1 -- no --> KEEP["Keep it in the one context"]
    Q1 -- yes --> Q2{"Identical meaning<br>in every one of them?"}
    Q2 -- no --> DUP["Duplicate it —<br>different models are fine"]
    Q2 -- yes --> Q3{"A generic marker or base port —<br>a role, no business method?"}
    Q3 -- yes --> BB["It is a building block:<br>use the library's type,<br>or propose it there"]
    Q3 -- no --> Q4{"A universal value object?<br>Money, Address"}
    Q4 -- yes --> VO["sharedkernel/domain/model/"]
    Q4 -- no --> Q5{"A port with business methods<br>every context reads the same way?"}
    Q5 -- yes --> PORT["sharedkernel/application/shared/"]
    Q5 -- no --> OUT["Probably does not belong<br>in the shared kernel"]
```

**Example - Shared Value Object:**
```java
// sharedkernel/domain/model/Money.java
public record Money(BigDecimal amount, Currency currency) implements Value {

    public Money {
        Objects.requireNonNull(amount);
        Objects.requireNonNull(currency);
        if (amount.scale() > 2) {
            throw new IllegalArgumentException("Money cannot have more than 2 decimal places");
        }
    }

    public Money add(Money other) {
        if (!this.currency.equals(other.currency)) {
            throw new IllegalArgumentException("Cannot add money with different currencies");
        }
        return new Money(this.amount.add(other.amount), this.currency);
    }
}
```
