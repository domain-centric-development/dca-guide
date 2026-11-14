# References & Further Reading

Domain-Centric Architecture synthesizes ideas from multiple foundational works and thought leaders. Below are the key sources that have influenced this architectural approach.

## Domain-Driven Design

**Books:**
- **[Domain-Driven Design: Tackling Complexity in the Heart of Software](https://www.domainlanguage.com/ddd/)** by Eric Evans (2003)
  - The seminal work that introduced DDD concepts
  - Defines tactical patterns: Entities, Value Objects, Aggregates, Domain Services
  - Defines strategic patterns: Bounded Contexts, Ubiquitous Language, Context Mapping
  - ISBN: 978-0321125217

- **[Implementing Domain-Driven Design](https://vaughnvernon.com/implementing-domain-driven-design/)** by Vaughn Vernon (2013)
  - Practical guide to implementing DDD patterns
  - Deep dive into Aggregates and bounded contexts
  - Event Sourcing and CQRS patterns
  - ISBN: 978-0321834577

- **[Domain-Driven Design Distilled](https://vaughnvernon.com/domain-driven-design-distilled/)** by Vaughn Vernon (2016)
  - Concise introduction to DDD core concepts
  - Great starting point for learning DDD
  - ISBN: 978-0134434421

**Online Resources:**
- [Domain Language - Eric Evans](https://www.domainlanguage.com/) - Official DDD resources
- [DDD Community](https://github.com/ddd-crew) - Tools, patterns, and community resources

## Hexagonal Architecture (Ports & Adapters)

**Articles:**
- **[Hexagonal Architecture](https://alistair.cockburn.us/hexagonal-architecture/)** by Alistair Cockburn (2005)
  - Original article introducing Ports & Adapters pattern
  - Foundation for dependency inversion in Domain-Centric Architecture

**Books:**
- **[Hexagonal Architecture Explained](https://alistair.cockburn.us/hexagonal-architecture-explained/)** by Alistair Cockburn & Juan Manuel Garrido de Paz (2024)
  - The authors' own current account, twenty years on: what a port is, how many an application has,
    and why the adapter count is not the interesting number
  - DCA's port granularity is narrower than the book's — see `architecture/elements.md`

**Books:**
- **[Get Your Hands Dirty on Clean Architecture](https://thombergs.gumroad.com/l/gyhdoca)** by Tom Hombergs (2019)
  - Practical implementation of Hexagonal Architecture
  - Detailed package structures and code examples
  - Spring Boot implementation patterns
  - ISBN: 978-1839211966

## Clean Architecture

**Books:**
- **[Clean Architecture: A Craftsman's Guide to Software Structure and Design](https://www.informit.com/store/clean-architecture-a-craftsmans-guide-to-software-structure-9780134494166)** by Robert C. Martin (2017)
  - Defines the dependency rule and layer structure
  - Framework independence principles
  - ISBN: 978-0134494166

**Articles:**
- **[The Clean Architecture](https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html)** by Robert C. Martin (2012)
  - Original blog post introducing Clean Architecture circles
- **[Composition Root](https://blog.ploeh.dk/2011/07/28/CompositionRoot/)** by Mark Seemann (2011)
  - The one place where an application's objects are put together; only applications have one

- **[Dependency Injection Principles, Practices, and Patterns](https://www.manning.com/books/dependency-injection-principles-practices-patterns)** by Mark Seemann and Steven van Deursen (2019)
  - The composition root, and wiring by hand without a container (Pure DI)

## Onion Architecture

The `onion` rule set (`DCA-ONI-*`) is named after this pattern. DCA keeps its central claim — all
coupling points inward, the domain model at the centre — and does not encode the ring layout itself;
`DCA-ONI-001/002/003` check the dependency direction and the domain's freedom from framework
metadata. Palermo's first ring is also the published support for putting repository *interfaces*
inside the application boundary rather than in infrastructure, which DCA otherwise presents only as
a deviation from Evans and Vernon.

**Articles:**
- **[The Onion Architecture](https://jeffreypalermo.com/2008/07/the-onion-architecture-part-1/)** by Jeffrey Palermo (2008)
  - Four-part series; coupling toward the centre, domain model innermost, infrastructure outermost
  - ArchUnit's own `onionArchitecture()` implements these rings — deliberately not used here, see
    `topics/archunit-governance.md`

## Strategic Design and Subdomains

**Books:**
- **[Learning Domain-Driven Design](https://www.oreilly.com/library/view/learning-domain-driven-design/9781098100124/)** by Vlad Khononov (2021)
  - Subdomain types (core, supporting, generic) and which patterns each one earns — the framing
    behind DCA's pattern selection per subdomain
  - ISBN: 978-1098100131

- **[Patterns, Principles, and Practices of Domain-Driven Design](https://www.wiley.com/en-us/Patterns%2C+Principles%2C+and+Practices+of+Domain+Driven+Design-p-9781118714706)** by Scott Millett & Nick Tune (2015)
  - Long-form treatment of context mapping and of aligning contexts with business capabilities
  - ISBN: 978-1118714706

## Team Topologies

**Books:**
- **[Team Topologies: Organizing Business and Technology Teams for Fast Flow](https://teamtopologies.com/book)** by Matthew Skelton & Manuel Pais (2019)
  - Four fundamental team types
  - Team interaction modes
  - Conway's Law and organizational design
  - ISBN: 978-1942788812

**Online Resources:**
- [Team Topologies Website](https://teamtopologies.com/) - Official resources and tools
- [Team Topologies Academy](https://teamtopologies.com/academy) - Training and workshops

## Spring Modulith

**Official Resources:**
- **[Spring Modulith Reference Documentation](https://docs.spring.io/spring-modulith/reference/)** - Official documentation
- **[Spring Modulith GitHub](https://github.com/spring-projects/spring-modulith)** - Source code and examples
- **[Spring Blog - Introducing Spring Modulith](https://spring.io/blog/2022/10/21/introducing-spring-modulith)** - Announcement and overview

**Presentations:**
- **[Spring Modulith – Spring for the Architecturally Curious Developer](https://www.youtube.com/watch?v=QX6lP-h-u8I)** by Oliver Drotbohm - SpringOne 2023

## Self-Contained Systems (SCS)

**Online Resources:**
- **[SCS Architecture](https://scs-architecture.org/)** - Official SCS website
  - Principles and characteristics
  - Comparison with microservices
  - Implementation examples

## Microservices & Distributed Systems

**Books:**
- **[Building Microservices: Designing Fine-Grained Systems](https://www.oreilly.com/library/view/building-microservices-2nd/9781492034018/)** by Sam Newman (2nd Edition, 2021)
  - Microservices patterns and practices
  - Service decomposition strategies
  - ISBN: 978-1492034025

- **[Monolith to Microservices](https://www.oreilly.com/library/view/monolith-to-microservices/9781492047834/)** by Sam Newman (2019)
  - Migration patterns from monolith to microservices
  - ISBN: 978-1492047841

## Event-Driven Architecture

**Books:**
- **[Designing Event-Driven Systems](https://www.confluent.io/designing-event-driven-systems/)** by Ben Stopford (2018)
  - Event-driven patterns with Apache Kafka
  - Free ebook from Confluent

**Articles:**
- **[Domain events: design and implementation](https://learn.microsoft.com/en-us/dotnet/architecture/microservices/microservice-ddd-cqrs-patterns/domain-events-design-implementation)** — Microsoft .NET microservices guidance
  - Where the line between a domain event and an integration event falls, and what each one may carry

**Long-running processes:**
- **[Sagas](https://www.cs.princeton.edu/research/techreps/598)** by Hector Garcia-Molina and Kenneth Salem (SIGMOD 1987)
  - A long-lived transaction as steps that commit one by one, each with a compensating step
- **[Process Manager](https://www.enterpriseintegrationpatterns.com/patterns/messaging/ProcessManager.html)** in *Enterprise Integration Patterns* by Gregor Hohpe and Bobby Woolf (2003)
  - A central unit that keeps the state of a sequence and decides the next step

## Software Architecture Patterns

**Books:**
- **[Patterns of Enterprise Application Architecture](https://www.martinfowler.com/books/eaa.html)** by Martin Fowler (2002)
  - Foundational enterprise patterns
  - Repository, Unit of Work, and more
  - ISBN: 978-0321127420

- **[Software Architecture: The Hard Parts](https://www.oreilly.com/library/view/software-architecture-the/9781492086888/)** by Neal Ford, Mark Richards, Pramod Sadalage, Zhamak Dehghani (2021)
  - Modern architectural decision-making
  - Trade-off analysis
  - ISBN: 978-1492086895

## Influential Blogs & Communities

**Blogs:**
- **[Martin Fowler's Blog](https://martinfowler.com/)** - Software architecture patterns and practices
- **[Vaughn Vernon's Blog](https://vaughnvernon.com/)** - DDD patterns and implementations
- **[Udi Dahan's Blog](https://udidahan.com/)** - SOA and DDD insights
- **[Tom Hombergs' Blog (Reflectoring)](https://reflectoring.io/)** - Clean/Hexagonal Architecture tutorials

**Communities:**
- **[DDD/CQRS Google Group](https://groups.google.com/g/dddcqrs)** - Active DDD community
- **[Software Architecture Slack](https://softwarearchitecture.slack.com/)** - Architecture discussions
- **[Virtual DDD](https://virtualddd.com/)** - Online DDD meetups and resources

## Related Patterns & Practices

**CQRS (Command Query Responsibility Segregation):**
- **[CQRS Pattern](https://martinfowler.com/bliki/CQRS.html)** by Martin Fowler
- **[CQRS Journey](https://docs.microsoft.com/en-us/previous-versions/msp-n-p/jj554200(v=pandp.10))** by Microsoft patterns & practices

**Event Sourcing:**
- **[Event Sourcing](https://martinfowler.com/eaaDev/EventSourcing.html)** by Martin Fowler
- **[Event Sourcing Basics](https://eventstore.com/blog/what-is-event-sourcing/)** by Event Store

**Aggregates:**
- **[Effective Aggregate Design](https://www.dddcommunity.org/library/vernon_2011/)** by Vaughn Vernon (3-part series)

**Results and exceptions:**
- **[Against Railway-Oriented Programming](https://fsharpforfunandprofit.com/posts/against-railway-oriented-programming/)** by Scott Wlaschin
  - The author of railway-oriented programming on where it stops: results for what the domain models and a
    caller handles, exceptions for what nobody handles where it happens
  - The cut DCA draws between a returned refusal and a thrown failure

## Testing

**Books:**
- **[xUnit Test Patterns: Refactoring Test Code](http://xunitpatterns.com/)** by Gerard Meszaros (2007)
  - The names for a test's state and its smells: Fresh Fixture, Shared Fixture, Minimal Fixture,
    Interacting Tests, Mystery Guest
- **[Software Engineering at Google](https://abseil.io/resources/swe-book)** edited by Titus Winters, Tom Manshreck
  and Hyrum Wright (2020), chapters 11–13 on testing
  - No logic in a test, DAMP over DRY, flaky tests, test doubles and the preference for real implementations
- **Clean Code** by Robert C. Martin (2008), chapter 9
  - The F.I.R.S.T. properties of a unit test: fast, independent, repeatable, self-validating, timely

**Articles:**
- **[Test Desiderata](https://testdesiderata.com/)** by Kent Beck (2019)
  - The properties a test can have and trade against each other, structure-insensitive among them
- **[Mocks Aren't Stubs](https://martinfowler.com/articles/mocksArentStubs.html)** by Martin Fowler (2007)
  - State against behaviour verification, the classical and the mockist style
- **[When to Mock](https://enterprisecraftsmanship.com/posts/when-to-mock/)** by Vladimir Khorikov (2020)
  - A dependency the application owns stays real; one it does not own is replaced at its boundary
- **[The Practical Test Pyramid](https://martinfowler.com/articles/practical-test-pyramid.html)** by Ham Vocke (2018)
- **[Write tests. Not too many. Mostly integration.](https://kentcdodds.com/blog/write-tests)** by Kent C. Dodds (2019)

## Acknowledgments

Domain-Centric Architecture stands on the shoulders of giants. Special recognition to:

- **Eric Evans** - For Domain-Driven Design and the concept of Bounded Contexts
- **Alistair Cockburn** - For Hexagonal Architecture and the Ports & Adapters pattern
- **Robert C. Martin (Uncle Bob)** - For Clean Architecture and the Dependency Rule
- **Vaughn Vernon** - For practical DDD implementation guidance
- **Matthew Skelton & Manuel Pais** - For Team Topologies and organizational patterns
- **Tom Hombergs** - For practical Hexagonal Architecture implementation examples
- **Oliver Drotbohm** - For Spring Modulith framework
- **The DDD Community** - For continuous evolution of patterns and practices

## Contributing to This Documentation
