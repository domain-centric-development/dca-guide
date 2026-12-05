# Repository vs. Store

DCA distinguishes two kinds of persistence-shaped output ports. Both `extend OutputPort`, but their **business semantics differ**:

## Repository

Collection-like interface for Aggregate Roots (Evans, Vernon).

- Exists **only** for Aggregate Roots
- Identity + lifecycle semantics: `findById()`, `save()`, `delete()`
- Extends the `Repository<T, ID>` marker
- One Repository per Aggregate Root — and the only output port that takes or returns the root whole: a second repository, a store or a gateway that saves or hands out the same root is a second writer of one aggregate (`DCA-TAC-035`, experimental). Ids and values of the root may appear in any port; a read model is no root

```java
public interface CustomerAccountRepository extends Repository<CustomerAccount, CustomerAccountId> {
    Optional<CustomerAccount> findById(CustomerAccountId id);
    void save(CustomerAccount account);
}
```

## Store

Records or queries operational data without an own aggregate lifecycle.

- Exists for **Value Objects, Events, or technical state** without an aggregate lifecycle
- Append-/record-style semantics: `record()`, `count()`, `exists()`, `reset()` — lookup by key is allowed; no aggregate `save()` / `delete()` semantics
- Extends the `Store` marker (`Store extends OutputPort`) — never the `Repository` marker
- Implementation lives in `adapter.outgoing/`
- Keeps the context's **own** operational data. A port that reads a neighbour context through its `api/` (an anti-corruption layer) is a plain output port, not a store

```java
public interface LoginProtectionStore extends Store {
    void record(LoginAttempt attempt);
    int  countRecentFailures(BaseStore baseStore, Email email, Duration window);
    boolean isLoginBlocked(BaseStore baseStore, Email email);
}
```

## Is it an aggregate?

The choice between the two ports follows from one question asked first: is the concept an aggregate? Neither its name
nor where it is kept decides; four criteria do, and all four must hold:

| # | Criterion | Question |
|---|---|---|
| 1 | Identity | Does it keep one identity for its whole life, independent of where it lies — not a path, not a row number? |
| 2 | Lifecycle by commands | Is it created, changed or ended by operations of the domain, each a method of the root? |
| 3 | Invariants on change | Must a rule spanning its parts hold after every change — one a stale or concurrent write could break? |
| 4 | Its own transaction | Can it be changed alone, without changing another aggregate in the same transaction? |

All four → an aggregate root and a repository. One missing → a value, an entity inside another aggregate, or data a
store records. Three signs that a concept marked as a value or kept behind a store is an aggregate after all:

- its state is loaded, changed and written back — a store method that replaces a whole state (`replace(lock)`,
  `write(text)`) is a repository's `save` without the aggregate;
- it is written through more than one port — one lifecycle with two ways in;
- the rule that must hold on a change sits in a use case ("a value a person wrote is never overwritten").

**Many entries decide nothing.** That a concept occurs many times says nothing about the port — orders are many
aggregates, one per order. A store fits when the single entry has no identity that matters and no lifecycle: it is
appended and then only queried — counted, checked for existence, searched — as login attempts are. A rule over the
set of entries decides by how strictly it must hold. If it may be slightly off under concurrency — block a login after
five failures, where a sixth that slips through does no harm — a store and a query decide it. If it must hold strictly
on every change — no seat booked twice — the set itself is the aggregate: the performance with its seats, one boundary
a concurrent write cannot break.

The same test cuts the domain model into packages: a concept that passes gets an aggregate package of its own with
root and repository; only values that fail it go into a concept module (see Cutting the domain model in the package
structure).

**Storage is the adapter's.** An aggregate is not a file and not a table. One file may hold one aggregate (the file
name its id), several (one row each, each with its own state), or one aggregate may span several files (a rule that
must hold across all of them makes them one boundary). The repository's adapter maps between the two; the model and
its ids are the same whether the adapter reads files today or a database later. A file adapter takes the digest of
what it read as the aggregate's version and refuses a save whose expected digest no longer matches — the lost-update
protection the aggregate rules ask for.

## A specification as a query

A specification exists so a port can be asked for what matches it. A repository or store method may take a
`Specification<T>` parameter (`findAll(Specification<Order> spec)`); the use case builds the specification in the
language of the domain and never sees a query.

- **The domain declares the specifications.** Each leaf is a type of its own whose state is values — value objects,
  ids, amounts — never a lambda: a lambda carries no data an adapter can read, so it cannot reach the database.
- **The building blocks combine them.** `and`, `or`, `not`, `allOf` and `anyOf` build immutable composite types that
  hold their operands as data. A project writes no combinators of its own.
- **The outgoing adapter translates the tree.** It walks the composites generically and maps each leaf type to a
  predicate through a mapping it owns — the SQL, the criteria, the filter document live there and nowhere else.
- **A leaf it cannot translate is refused by name.** The adapter raises a named failure; it never falls back to
  loading every entry and filtering in memory. `isSatisfiedBy` stays for the candidate already in hand — a guard in
  the aggregate, a check in a use case, an in-memory adapter in a test.

```java
// domain: a leaf is data
public record OverdueSince(LocalDate date) implements Specification<Invoice> {
    public boolean isSatisfiedBy(Invoice invoice) { return invoice.dueDate().isBefore(date); }
}

// adapter: composites generically, each leaf by its own mapping
String toWhere(Specification<Invoice> spec) {
    if (spec instanceof AndSpecification<Invoice> s) return "(" + toWhere(s.left()) + " AND " + toWhere(s.right()) + ")";
    if (spec instanceof NotSpecification<Invoice> s) return "NOT " + toWhere(s.negated());
    // … OrSpecification, AllOfSpecification, AnyOfSpecification
    if (spec instanceof OverdueSince s) return "due_date < '" + s.date() + "'";
    throw new UntranslatableSpecificationException(spec);
}
```

## Decision matrix

| Criterion | Repository | Store |
|---|---|---|
| Stored object | Aggregate Root | Value Object / operational data |
| Aggregate lifecycle | yes — `save`, `delete` | no — `record`, `count`, `exists`; lookup by key allowed |
| Marker | `extends Repository<T, ID>` | `extends Store` |
| Examples | `CustomerAccountRepository`, `OrderRepository` | `LoginProtectionStore`, `AuditLogStore`, `EventStore` |

## Rules of thumb

1. Lookup by key (`findById`) is allowed on a Store too; aggregate lifecycle determines Repository semantics.
2. Need `record()` or `count()`? → Store (the object is recorded, not managed).
3. In doubt: if the stored object is a `Value` or a record, it's almost always a Store.

> **Note on EventStore (Event Sourcing):** The `EventStore` from Event Sourcing is a *specialization* of Store — one specifically for Domain Events that supports aggregate reconstruction. The general `Store` is the broader pattern for any operational data.

> **Note on cross-cutting `*Response` classes:** Generic Response classes (a base `Response`, `SimpleResponse`) belong in the **shared kernel's adapter-incoming package**, not in any individual bounded context. ArchUnit rules that check `*Response` placement must include the shared kernel adapter — discover its package dynamically via `@SharedKernel` rather than hardcoding the name (`shared` / `common` / `core` / `sharedkernel`). A home-grown `ErrorResponse` is not among them: a refused request answers with an RFC 9457 problem document, which the framework already provides.

## Why the distinction matters

The naming is part of the Ubiquitous Language. A reader should know from the interface name alone whether they're dealing with a managed aggregate (Repository) or recorded data (Store) — without opening the implementation. Both are technically Output Ports in hexagonal architecture, but the business role is fundamentally different.

## Separate domain and persistence model

A repository implementation maps between two models: the aggregate the domain owns, and the
persistence type the ORM owns. The aggregate never carries persistence metadata — the mapping lives
in the outgoing adapter.

```java
// {context}/domain/model/Order.java — pure domain, no ORM metadata
public class Order implements AggregateRoot<Order, OrderId> {
    private final OrderId id;
    private final CustomerId customerId;
    private Money total;

    public void addLine(OrderLine line) { /* invariants */ }
    public void cancel() { /* invariants */ }
}

// {context}/adapter/outgoing/persistence/OrderEntity.java — the persistence model
@Entity
@Table(name = "orders")
class OrderEntity {
    @Id private String id;
    private String customerId;
    private BigDecimal totalAmount;
    private String currency;

    Order toDomain() {
        return Order.reconstitute(new OrderId(id), new CustomerId(customerId),
                                  new Money(totalAmount, Currency.getInstance(currency)));
    }

    static OrderEntity fromDomain(Order order) { /* … */ }
}

// {context}/adapter/outgoing/persistence/JpaOrderRepository.java — implements the output port
@Component
class JpaOrderRepository implements OrderRepository {
    private final SpringDataOrderRepository orders;

    @Override public Order save(Order order) {
        return orders.save(OrderEntity.fromDomain(order)).toDomain();
    }

    @Override public Optional<Order> findById(OrderId id) {
        return orders.findById(id.value()).map(OrderEntity::toDomain);
    }
}
```

Reconstitution goes through the aggregate's own reconstitution method, which raises no creation
event — an adapter must never rebuild an aggregate by calling its creation factory.

## Domain Gateway

Neither a repository nor a store, and not an output port: a read-only interface in the domain layer, implemented by an outgoing adapter. By default the use case reads facts through output ports and passes them as parameters; a domain service receives a gateway only when the facts are too many to load up front or which facts are needed is known only during the computation. Its adapter may read through output ports — a repository, a neighbour context's `api/`. It is the read-only alternative to a repository in the domain, so no write happens there unnoticed.
