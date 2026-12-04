# ArchUnit Governance for Domain-Centric Architecture

**Automated Architectural Testing and Enforcement**

> **Prerequisites:** This document shows how to implement automated architecture testing for [Domain-Centric Architecture](../README.md) using ArchUnit. Read the main document first for core patterns and rules.

---

## Table of Contents

1. [Introduction](#introduction)
2. [Setup and Configuration](#setup-and-configuration)
3. [Core Rule Categories](#core-rule-categories)
4. [Complete Test Suites](#complete-test-suites)
5. [Context-Specific Rule Sets](#context-specific-rule-sets)
6. [Adoption Path (Tiers)](#adoption-path-tiers)
7. [Tuning the Rule Catalog](#tuning-the-rule-catalog)
8. [Best Practices](#best-practices)
9. [CI/CD Integration](#cicd-integration)
10. [The Rule Suite's Output](#the-rule-suites-output)
11. [Common Pitfalls and Solutions](#common-pitfalls-and-solutions)

---

## Introduction

### What is ArchUnit?

**ArchUnit** is a Java library that allows you to test your architecture using unit tests. It verifies that your code follows defined architectural rules by analyzing compiled classes. **ArchUnitNET** is its .NET port; the DCA rule catalog exists for both, under the same rule ids (see [.NET: ArchUnitNET](#net-archunitnet)).

**Key Capabilities:**
- ✅ Enforce layer dependencies
- ✅ Verify package structure
- ✅ Check naming conventions
- ✅ Validate framework independence
- ✅ Ensure DDD pattern compliance
- ✅ Detect cyclic dependencies

### Why Use ArchUnit for Domain-Centric Architecture?

**Problem Without ArchUnit:**
- Architecture erodes over time ("broken window theory")
- Violations discovered late in code review or production
- Inconsistent application of patterns across team
- New developers may not understand architectural rules
- Refactoring introduces accidental violations

**Solution With ArchUnit:**
- Architecture violations fail the build immediately
- Continuous enforcement on every commit
- Executable documentation of architecture rules
- Onboarding tool for new developers
- Confident refactoring with safety net

### Benefits

1. **Prevents Architectural Drift** - Rules enforced automatically on every build
2. **Living Documentation** - Architecture rules as executable tests
3. **Early Detection** - Catch violations before code review
4. **Team Alignment** - Explicit, verifiable architectural guidelines
5. **Confident Refactoring** - Safety net when restructuring code
6. **Reduced Code Review** - Automated checks reduce manual review burden

---

## Setup and Configuration

The DCA rules ship as a library — `dev.domaincentric:dca-archunit` — pinned to the building blocks
your code implements (`dev.domaincentric:dca-building-blocks`). A project adds one dependency and one
test class; the rule categories below explain what that class checks and serve as templates for the
project-specific rules you add next to it.

### Gradle Dependency

```kotlin
dependencies {
    implementation("dev.domaincentric:dca-building-blocks:0.4.0")
    testImplementation("dev.domaincentric:dca-archunit:0.13.0")     // brings ArchUnit
    testImplementation("org.junit.jupiter:junit-jupiter")
}
```

### Maven Dependency

```xml
<dependency>
    <groupId>dev.domaincentric</groupId>
    <artifactId>dca-archunit</artifactId>
    <version>0.13.0</version>
    <scope>test</scope>
</dependency>
```

### Basic Test Class Structure

```java
package com.company.project;

import dev.domaincentric.dca.archunit.DcaLayout;
import dev.domaincentric.dca.archunit.junit.DcaArchitectureTest;

/**
 * Runs the whole DCA rule catalog against this code base.
 * Every rule appears as one dynamic test, named "[DCA-TAC-001] Aggregate roots must …".
 */
class ArchitectureTest extends DcaArchitectureTest {

    @Override
    protected DcaLayout layout() {
        return DcaLayout.forBasePackage("com.company.project");
    }
}
```

That is the complete test. `DcaLayout` tells the rules where your code lives; its defaults are the
package conventions of this guide (`domain`, `application`, `adapter/incoming`, `adapter/outgoing`,
`infrastructure`, `*UseCase`, `*InputPort`). Deviations are declared, not hidden:

```java
DcaLayout.forBasePackage("com.company.project")
    .withIncomingSubpackage("in")                 // adapter/in instead of adapter/incoming
    .withOutgoingSubpackage("out")
    .withUseCaseSuffix("ApplicationService")
    .withControllerSuffix("Page")
    .withTimestampTypes("com.company.platform.Timestamp")   // what a domain event stores its time in
    .withReconstitutingFactories("rehydrate")      // the factory that rebuilds a stored aggregate
    .allowingInDomain("org.jmolecules..")         // extra third-party packages tolerated in the domain
    .withFrameworkAnnotations(FrameworkAnnotations.jakarta());   // default: spring()
```

The rules never name a framework. Where a rule needs one — the optional stereotype of a use case, the
annotations a domain model must not carry, the transactional annotation, the controller stereotypes,
a module system's declarations — it reads a *role* from `FrameworkAnnotations`: `injectable`,
`webController`, `restController`, `transactional`, `eventListener`, `moduleDeclaration`,
`publishedInterface`, `persistenceEntity`, `injectionSite`, `persistenceMapping`, `transportStatus`,
and the two the rules match as class dependencies rather than as annotations, `transactionApi` and
`transactionManager`. Each role is a list of fully qualified names.
Presets fill them: `spring()` (the default), `jakarta()` (CDI scopes, JAX-RS, JTA, JPA), `quarkus()`,
`micronaut()`, and `none()` for a hand-wired application. Adjust a single role when your platform
has its own annotation:

```java
DcaLayout.forBasePackage("com.company.project")
    .withFrameworkAnnotations(
        FrameworkAnnotations.jakarta().withRestController("com.company.platform.Endpoint"));
```

A role may hold several annotations because frameworks overlap: the Spring preset accepts Spring's
`@Transactional` and JTA's `jakarta.transaction.Transactional` alike (Spring honours both), the
Micronaut preset its own and JTA's. A rule that requires the role accepts any of them; a rule that
forbids it forbids all of them.

An empty role is not an error: a rule that forbids it has nothing to forbid, a rule that requires it
selects nothing, and the rules about transactions then count only the explicit `TransactionBoundary`.

The same idea covers the building blocks themselves. The rules do not name `AggregateRoot`,
`Repository` or `InputPort` as types either — they read a *role* from `DcaMarkers`, resolved by fully
qualified name, and the default vocabulary is the one the building blocks ship. A code base that
already has its own markers, or another library's, keeps them and says so once:

```java
DcaLayout.forBasePackage("com.company.project")
    .withMarkers(
        DcaMarkers.dca()
            .named("company")
            .withAggregateRoot("com.company.platform.ddd.AggregateRoot")
            .withRepository("com.company.platform.ddd.Repository"));
```

It is then governed by the whole catalog, instead of switching off the rules that would have selected
nothing. `withRole("aggregateRoot", "...")` sets a role by name where the code is generated rather
than written. A role names one type and must not be blank: an empty role would select nothing
and report success, which is the failure mode these rules exist to prevent. Selection is by
assignability, so the marker may be an interface or a base class. A code base that marks its building
blocks with annotations instead points the role at the annotation —
`withValue(DcaMarker.ofAnnotation("com.company.platform.ddd.ValueObject"))` — or, while a migration has
both, at either: `DcaMarker.anyOf(DcaMarker.ofType(...), DcaMarker.ofAnnotation(...))`. The annotation
counts on the class and on its supertypes. A package never names a building block: it says where a
type sits, not what it is, and the role refuses it. The test report
names the vocabulary in use — `building block markers: dca (library default)`, or the name and the
roles that differ — so a wrong vocabulary is visible instead of silently selecting nothing.

Three roles name annotations rather than supertypes: `boundedContext` and `sharedKernel` on a
`package-info`, `integrationEventType` on an integration event. A project's own `@BoundedContext(name,
description)` serves like the library's; the rules read its members by name from the compiled class,
so `CLASS` retention is enough, and a member the rules need and the annotation lacks is reported with
package and member. When no package declares a shared kernel, `{base}.sharedkernel` (the configured
sub-package) is taken as one. The relationship annotations (`@Upstream`, `@ExternalUpstream`,
`@Partnership`, `@OpenHostService`) stay the library's: the rules read their nested values.

Commands and queries are roles too. The rules recognise them by name by default — a use case's input
ending in `Command` or `Query` — and a code base that names every input `…Command`, the read-only
ones included, would have its queries reported as commands. It points the roles at what tells them
apart in its code: `DcaMarkers.dca().withCommand(DcaMarker.ofType("com.company.platform.Command"))`, or
an annotation. Renaming the read-only inputs `…Query` is the other way out.

The layers are found the same way. By default a layer is its package below a module root —
`domain`, `application`, `adapter.incoming`, `adapter.outgoing`, `infrastructure`. A code base whose
packages say it differently names the package, or the annotation it already uses for the layer:

```java
DcaLayout.forBasePackage("com.company.project")
    .withOutgoingAdapter(DcaMarker.anyOf(
        DcaMarker.ofPackage("adapter.out"),
        DcaMarker.ofAnnotation("com.company.platform.arch.OutgoingAdapterLayer")));
```

An annotation on a `package-info` holds for the whole package tree below it; one on a single class
places that class, wherever it sits. The annotation wins over the path, and the report lists every
package where it overrides one, and every package that declares another layer than a package above
it — one layer per subtree. In .NET the attribute sits on the type, as an assembly attribute that
names a namespace (it holds for that namespace and the ones below), or on the whole assembly; the
type's own wins, then the named namespace, then the assembly, then the path. The library ships no annotations of its own for layers or roles; it
reads the ones a project has. Which kind fits which: a layer by package or annotation, a building
block by supertype or annotation, a command and a query also by name. `DCA-LAY-007` (experimental)
lists the classes of a module that sit in no layer — a mapper beside the adapter packages, a class
whose layer is declared only on its neighbour — because every rule written for a layer passes over
them.

A few conventions are settings of the layout, so a code base that chose differently says so once
instead of switching rules off:

```java
DcaLayout.forBasePackage("com.company.project")
    .withExcludedPackages("com.company.project.boot")   // a start-up module named like a layer
    .withInputPortSuffix("UseCase")                      // DCA-NAM-003: interfaces named *UseCase
    .withLocalOutputPorts("com.company.project.platform.LocalPort"); // DCA-USE-013: never remote
```

A local output port is one that never leaves the process — a hasher, a clock, a metrics port — so a
use case may call it inside its transaction; selection is by assignability, so one own supertype
covers them all.

Usually you name no preset at all: `DcaLayout.forBasePackage` detects the framework on the test class
path and picks the matching preset — Spring when it finds nothing — and the test report names the
choice as its first entry: `framework annotations: quarkus (detected; also jakarta)`, `spring
(default)`, `spring (default; undecided: micronaut, quarkus)` when two frameworks of equal standing are
present and none is chosen, `jakarta (explicit)`. A wrong default is therefore visible instead of silently selecting
nothing. To choose by hand without code, put `dca.framework=micronaut` into `dca-archunit.properties`;
an explicit `withFrameworkAnnotations(...)` in code wins over both. A framework the library does not
know ships its preset in a library of its own — one class implementing
`FrameworkAnnotationsProvider`, one `META-INF/services` line — and is detected, selectable and reported
like a built-in.

Without JUnit — from any test framework or a build step:

```java
DcaArchitecture arch = DcaArchitecture.load(DcaLayout.forBasePackage("com.company.project"));
DcaRules.checkAll(arch);          // throws on the first violated rule; checkAll(arch, selection) to tune
```

Which rules run, and how strictly, is the subject of [Tuning the Rule Catalog](#tuning-the-rule-catalog).

### What the Import Must See

A rule can only report what the import found. `DcaArchitecture.load(layout)` reads the class path of
the running test and keeps every class below the base package — from the compiled classes of the
module under test and from jars alike. Jars matter: in a multi-module build every other module reaches
the test class path as a jar, and a module that is not imported has no contexts, no aggregates and no
violations. Every rule about it then passes.

Two mechanisms keep that silence from reading as success:

- `load` refuses an import that found no class below the base package while the project's own output
  — the directories on the test class path, test output and the DCA libraries left out — holds
  production classes elsewhere. A misspelt base package ends as a failed test that names one of those
  classes, not as a green suite. A test module that depends on no production module ends the same way
  when it has code of its own; when it has none, its siblings reach it only as jars, and a jar of a
  sibling module cannot be told from a third-party library.
- `DCA-STR-011` fails when no package declares `@BoundedContext`. The structural rules govern a module
  by its layers and need no declaration; the context-map and isolation rules select over the declared
  contexts, and without one they assert nothing. A code base that deliberately declares no context
  switches the rule off with a recorded reason. `DCA-STR-012` does the same for the layers: it fails
  when no package carries one of the configured layer segments.

A project without production code is none of these cases: there is nothing to govern yet. A class
that only starts the program is no production code either — a top-level class that extends and
implements nothing, declares no field and no nested type, takes no constructor parameter and whose
only declared method is `public static void main(String[])`, annotations allowed. That is the class an
application generator writes, so a freshly generated project counts as empty. The import finds no
other class, the project's output holds none either, so `load` passes and says so in the report, and
`DCA-STR-011` and `DCA-STR-012` pass as well. The shape decides, not an annotation. The suite is green
until the first class of another shape exists; from then on both mechanisms apply.

The module that runs the architecture test therefore depends on every module that holds production
code. Where a third-party artifact ships the project's own base package, narrow the import instead of
widening the test module:

```java
DcaArchitecture.load(
    DcaLayout.forBasePackage("com.company.project"),
    ImportOption.Predefined.DO_NOT_INCLUDE_TESTS,
    ImportOption.Predefined.DO_NOT_INCLUDE_JARS);   // sibling modules are then excluded as well
```

In .NET the assemblies are named instead of found: `DcaArchitecture.Load(layout, assemblies)` reads
exactly what it is passed, so the test project references every production project and passes every
assembly. `Load` refuses a run whose assemblies hold types of the project but none below the root
namespace, and `DCA-STR-011` and `DCA-STR-012` cover the missing declarations there under the same ids.
Assemblies without a type of the project other than the one that starts the program are a project
without production code: `Load` passes with a notice, and so do both rules. The type that starts the
program is the `Program` the compiler writes for top-level statements, or a class whose only method is
a static `Main` — so the application `dotnet new web` writes starts green.

### Adding Project-Specific Rules

The library covers the architecture; your project has rules of its own (a forbidden legacy package, a
naming rule for a protocol). Write them with plain ArchUnit next to the catalog test:

```java
package com.company.project;

import com.tngtech.archunit.core.importer.ImportOption;
import com.tngtech.archunit.junit.AnalyzeClasses;
import com.tngtech.archunit.junit.ArchTest;
import com.tngtech.archunit.lang.ArchRule;

import static com.tngtech.archunit.lang.syntax.ArchRuleDefinition.*;

@AnalyzeClasses(
    packages = "com.company.project",
    importOptions = {
        ImportOption.DoNotIncludeTests.class,
        ImportOption.DoNotIncludeJars.class
    }
)
public class ProjectRulesTest {

    @ArchTest
    static final ArchRule no_legacy_persistence =
        noClasses()
            .that().resideInAPackage("..domain..")
            .should().dependOnClassesThat()
                .resideInPackage("com.company.legacy..");
}
```

**Key Annotations:**
- `@AnalyzeClasses` - Defines which packages to analyze
- `@ArchTest` - Marks a field or method as an architecture test
- `importOptions` - Excludes tests and external libraries from analysis

The rule categories below are written in this plain form: they show what each `DCA-*` rule
checks and how to express a rule of the same kind yourself.

### .NET: ArchUnitNET

The same catalog exists for C# — `DomainCentric.ArchRules` on ArchUnitNET, with the xUnit base
class `DomainCentric.ArchRules.Xunit`. Rule ids are identical to the Java library's, so a team, a
review checklist or a knowledge base can speak of `DCA-TAC-001` in either language.

```text
dotnet add package DomainCentric.BuildingBlocks            # production projects
dotnet add package DomainCentric.ArchRules.Xunit           # the architecture test project
```

```csharp
using System.Reflection;
using DomainCentric.ArchRules;
using DomainCentric.ArchRules.Xunit;

public sealed class ArchitectureTest : DcaArchitectureTest
{
    protected override DcaLayout Layout => DcaLayout.ForRootNamespace("Company.Project");

    protected override IEnumerable<Assembly> Assemblies =>
        new[] { typeof(Company.Project.Cart.CartContext).Assembly, typeof(Program).Assembly };
}
```

Every rule runs as its own theory case named by id. The rules work on namespaces, so one project
per bounded context is fine — pass all assemblies. Differences worth knowing:

- **Debug builds only.** `DcaArchitecture.Load` refuses optimized assemblies: the compiler emits async
  state machines as structs there, and ArchUnitNET drops them, which would hide every dependency
  that occurs only inside an `async` method. `dotnet test` builds Debug by default.
- **Context declaration** is a marker class in the context's root namespace carrying
  `[BoundedContext]`, not a `package-info`.
- **Framework types by role, too.** `FrameworkTypes.AspNetCore()` is the default (controller base
  class, `[ApiController]`, page-model base, `TransactionScope`); `FrameworkTypes.None()` leaves every
  role empty, a `with` expression adjusts one. .NET has no injectable stereotype, so the **Java rules
  that check only a container stereotype** are listed as *not applicable*; six `DCA-NET`
  rules exist only for .NET (synchronous domain, `Async` suffix on port methods, an awaitable and
  cancellable use-case contract, records for values and ids, no persistence framework in the
  application layer). Two of those six — the synchronous domain and the persistence-free application
  layer — say something about architecture rather than about C#; Java has no twin for them yet, and
  their `checks` texts say so.
- **No baseline dial** (`frozen`): ArchUnitNET has no `FreezingArchRule`; lower such rules to a warning
  instead. The `dca-archunit.properties` keys are otherwise the same.

---

## Core Rule Categories

Each category below corresponds to one or more rule sets of the library (`layered`/`onion`, `hexagonal`,
`tactical`, `strategic`, `naming`, `cycles`, `contextmap`, `errors`, …). The code is what the library runs,
written out in plain ArchUnit so you can read what a rule checks — and copy its shape for a rule of
your own.

**Two ArchUnit conveniences are deliberately not used.** `layeredArchitecture()` is reported as a
diagnostic only (`DCA-LAY-001`) because traditional layering contradicts Ports and Adapters — see
that rule's rationale. `onionArchitecture()` is not used either: it implements Palermo's rings
literally, with a fixed placement for domain model, domain services, application services and
adapters. DCA keeps Palermo's claim that all coupling points inward and leaves the filing inside a
layer to the team, so `DCA-ONI-001/002/003` check the dependency direction and the domain's freedom
from framework metadata instead of a ring layout.

### 1. Layer Dependency Rules

Enforce that dependencies only point inward toward the domain.

```java
@ArchTest
static final ArchRule domain_should_not_depend_on_outer_layers =
    noClasses()
        .that().resideInAPackage("..domain..")
        .should().dependOnClassesThat()
            .resideInAnyPackage(
                "..application..",
                "..adapter..",
                "..infrastructure.."
            )
        .because("Domain must be independent of outer layers");

@ArchTest
static final ArchRule application_should_not_depend_on_adapters =
    noClasses()
        .that().resideInAPackage("..application..")
        .should().dependOnClassesThat()
            .resideInAnyPackage("..adapter..", "..infrastructure..")
        .because("Application should only depend on domain");

@ArchTest
static final ArchRule adapters_should_not_depend_on_infrastructure =
    noClasses()
        .that().resideInAPackage("..adapter..")
        .should().dependOnClassesThat()
            .resideInPackage("..infrastructure..")
        .because("Adapters should not depend on infrastructure layer");

@ArchTest
static final ArchRule layered_architecture_is_respected =
    layeredArchitecture()
        .consideringAllDependencies()

        .layer("Domain").definedBy("..domain..")
        .layer("Application").definedBy("..application..")
        .layer("Adapter").definedBy("..adapter..")
        .layer("Infrastructure").definedBy("..infrastructure..")

        .whereLayer("Domain").mayNotAccessAnyLayer()
        .whereLayer("Application").mayOnlyAccessLayers("Domain")
        .whereLayer("Adapter").mayOnlyAccessLayers("Application", "Domain")
        .whereLayer("Infrastructure").mayAccessAnyLayer()

        .because("Dependencies must point inward toward domain");
```

### 2. Framework Independence Rules

Use cases may be registered by configuration or carry an injectable stereotype. A
static reference does not prove registration, and runtime scanning need not leave one;
`DCA-NAM-002` therefore only lists unannotated Java operations as an informational
diagnostic. It never fails. .NET registration is code and has no stereotype counterpart.
Outgoing adapters may reuse global and own-module infrastructure; another module's
infrastructure remains private (`DCA-HEX-005`).

Domain metadata is classified by configured roles, including members and composed
metadata. Types prohibit injectable/container, persistence-entity and transactional
roles; fields (and .NET properties) prohibit injection-site and persistence-mapping
roles; methods prohibit transaction and event-listener roles, plus setter injection
except on events; constructors prohibit injection-site metadata. Java detects direct
and meta-annotations. .NET checks an attribute's namespace and every base attribute
type against persistence, injection, transaction and container namespace lists; no
event-listener attribute role is configured by default. Unclassified metadata is
allowed by this check, without claiming it harmless. Events, services, factories and
specifications have exclusive `ADV-004/011/015/018` ownership; `ONI-003` owns the
remaining domain-model types, so one type is never reported twice for metadata.

The following examples illustrate individual checks; the published rules apply the complete role policy above.

```java
@ArchTest
static final ArchRule domain_should_be_framework_agnostic =
    noClasses()
        .that().resideInAPackage("..domain..")
        .should().dependOnClassesThat()
            .resideInAnyPackage(
                "org.springframework..",
                "jakarta.persistence..",
                "javax.persistence..",
                "org.hibernate..",
                "jakarta.validation..",
                "javax.validation.."
            )
        .because("Domain must be framework-agnostic");

@ArchTest
static final ArchRule domain_should_not_use_jpa_annotations =
    noFields()
        .that().areDeclaredInClassesThat().resideInAPackage("..domain..")
        .should().beAnnotatedWith("jakarta.persistence.Id")
        .orShould().beAnnotatedWith("jakarta.persistence.Column")
        .orShould().beAnnotatedWith("jakarta.persistence.ManyToOne")
        .orShould().beAnnotatedWith("jakarta.persistence.OneToMany")
        .because("Domain should not use JPA annotations - use separate persistence model");

@ArchTest
static final ArchRule application_should_be_framework_agnostic =
    noClasses()
        .that().resideInAPackage("..application..")
        .should().dependOnClassesThat()
            .resideInAnyPackage(
                "org.springframework.web..",
                "jakarta.ws.rs..",
                "org.springframework.data.."
            )
        .because("Application layer should not depend on web or persistence frameworks");

@ArchTest
static final ArchRule application_layer_can_use_minimal_spring =
    classes()
        .that().resideInAPackage("..application..")
        .should().onlyDependOnClassesThat()
            .resideInAnyPackage(
                "..domain..",
                "..application..",
                "..sharedkernel..",
                "java..",
                "org.springframework.stereotype..",  // @Service is acceptable
                "org.springframework.transaction.."   // @Transactional is acceptable (pragmatic)
            )
        .because("Application can use minimal Spring annotations for pragmatism");
```

### 3. DDD Pattern Rules

Validate proper implementation of DDD tactical patterns.

The immutability rules check **shallow instance state**, including inherited fields and
setter methods, on ordinary classes and records alike. Java classes must be final (or
records) with final fields; C# classes must be sealed or records with readonly fields
and get-only or init-only properties. Structs are inspected too. Referenced objects and
collection contents are not recursively checked. Record syntax alone is not proof of
immutability. `DCA-NET-004` requires struct values to be readonly; immutable classes
with equality remain valid. `DCA-TAC-012` checks equality for hand-written structs.
`DCA-USE-015` checks both class and struct results for exposed identities.

```java
@ArchTest
static final ArchRule aggregates_should_implement_aggregate_root =
    classes()
        .that().haveSimpleNameEndingWith("Aggregate")
        .or().areAnnotatedWith("AggregateRoot")  // If you have custom annotation
        .should().implement(AggregateRoot.class)
        .because("Aggregates must implement AggregateRoot marker interface");

@ArchTest
static final ArchRule value_objects_should_be_immutable =
    classes()
        .that().implement(Value.class)
        .should().haveOnlyFinalFields()
        .andShould().haveOnlyPrivateConstructors()  // Force factory methods
        .because("Value Objects must be immutable");

// The Entity marker already declares id(), so requiring the method checks what the
// compiler enforces. What is worth checking is that the identity is a value object:
// a field whose *type* implements the Id marker. Matching on a field *name* ending in
// "id" accepts valid, paid and uuid, and passes an entity that has no identity at all.
@ArchTest
static void entities_should_have_an_identity_field(JavaClasses classes) {
    var violations = classes.stream()
        .filter(c -> c.isAssignableTo(Entity.class) && !c.isInterface() && !c.getModifiers().contains(ABSTRACT))
        .filter(c -> c.getAllFields().stream().noneMatch(f -> f.getRawType().isAssignableTo(Id.class)))
        .map(JavaClass::getName)
        .toList();

    assertThat(violations)
        .as("Entities must hold their identity as a field typed as an Id value object")
        .isEmpty();
}

@ArchTest
static final ArchRule domain_events_should_be_immutable =
    classes()
        .that().implement(DomainEvent.class)
        .should().haveOnlyFinalFields()
        .because("Domain Events must be immutable (they represent past facts)");

@ArchTest
static final ArchRule domain_services_should_be_stateless =
    classes()
        .that().implement(DomainService.class)
        .should().haveOnlyFinalFields()
        .because("Domain Services should be stateless");

@ArchTest
static final ArchRule aggregates_should_be_in_domain_model =
    classes()
        .that().implement(AggregateRoot.class)
        .should().resideInAPackage("..domain.model..")
        .because("Aggregates belong in domain model package");

@ArchTest
static final ArchRule domain_events_should_be_in_domain_model_package =
    classes()
        .that().implement(DomainEvent.class)
        .should().resideInAPackage("..domain.model..")
        .because("Domain Events live beside the aggregate that raises them");
```

**Publishing the events is the use case's obligation.** Raising an event and storing the aggregate
are two halves of one operation: an aggregate that is saved while still holding its events loses
them, and — with an identity-mapped or in-memory repository, where the same instance stays around —
they may be published later by an unrelated use case, out of context. Structural rules cannot see
this, but a custom `ArchCondition` can:

```java
ArchCondition<JavaClass> publishAfterSaving =
    new ArchCondition<>("publish the aggregate's domain events after saving it") {
        @Override
        public void check(JavaClass item, ConditionEvents events) {
            boolean saves = item.getMethodCallsFromSelf().stream()
                .anyMatch(call -> call.getTarget().getName().equals("save")
                    && call.getTargetOwner().isAssignableTo(Repository.class));
            if (!saves) {
                return;
            }
            boolean publishes = item.getMethodCallsFromSelf().stream()
                .anyMatch(call -> call.getTarget().getName().equals("publishAndClearEvents")
                    && call.getTargetOwner().isAssignableTo(DomainEventPublisher.class));
            events.add(publishes
                ? SimpleConditionEvent.satisfied(item, item.getSimpleName() + " publishes after saving")
                : SimpleConditionEvent.violated(item,
                    item.getSimpleName() + " saves an aggregate without publishing its domain events"));
        }
    };

@ArchTest
static final ArchRule use_cases_that_save_must_publish =
    classes()
        .that().resideInAPackage("..application..")
        .and().haveSimpleNameEndingWith("UseCase")
        .and().areNotInterfaces()
        .should(publishAfterSaving)
        .because("Unpublished events are lost, and events left on a stored aggregate may surface later out of context");
```

This condition looks at the class as a whole, which is enough to teach the idea. Two things it does
not see: a publication in one method covers a save in an *unrelated* method, and a helper shared by
two entry methods appears to connect them. A production version — the published `DCA-USE-009` rule
does this — follows the calls within the class and judges every *entry path*: each entry point that
reaches a `save` — a method callable from outside the class, or one nothing in the class calls — must
also reach a `publishAndClearEvents`; a public method stays an entry point when a wrapper calls it. Even
then, bytecode does not say in which order the two calls run or that they concern the same aggregate,
and ArchUnit attributes a lambda's body to the enclosing method; those remain review checks.

Note the rule demands the call **unconditionally**, not only where an event is expected: whether an
action raised one is the aggregate's business, and a use case that publishes only "when needed"
breaks silently the day an aggregate starts raising an event it did not raise before.

### 4. Naming Convention Rules

Enforce consistent naming across the codebase.

```java
@ArchTest
static final ArchRule input_ports_should_follow_naming =
    classes()
        .that().resideInAPackage("..application..")
        .and().areInterfaces()
        .and().areAssignableTo(InputPort.class)
        .and().doNotHaveSimpleName("InputPort")
        .and().doNotHaveSimpleName("UseCase")
        .should().haveSimpleNameEndingWith("InputPort")
        .because("Input ports are matched by marker, not by package: DCA places each input port "
               + "in its own use-case folder, so there is no ..application.port.in.. to point at");

@ArchTest
static final ArchRule use_case_implementations_should_follow_naming =
    classes()
        .that().implement(InputPort.class)
        .and().areNotInterfaces()
        .should().haveSimpleNameEndingWith("UseCase")
        .orShould().haveSimpleNameEndingWith("Service")
        .because("Use case implementations should follow naming conventions");

@ArchTest
static final ArchRule repositories_should_follow_naming =
    classes()
        .that().areAssignableTo(Repository.class)
        .and().areInterfaces()
        .should().haveSimpleNameEndingWith("Repository")
        .because("Repository interfaces should end with 'Repository'");

@ArchTest
static final ArchRule repository_adapters_should_follow_naming =
    classes()
        .that().implement(Repository.class)
        .and().areNotInterfaces()
        .should().haveSimpleNameEndingWith("RepositoryAdapter")
        .orShould().haveSimpleNameEndingWith("RepositoryImpl")
        .because("Repository implementations should follow naming conventions");

@ArchTest
static final ArchRule commands_should_follow_naming =
    classes()
        .that().resideInAPackage("..application..")
        .and().areRecords()
        .should().haveSimpleNameEndingWith("Command")
        .orShould().haveSimpleNameEndingWith("Query")
        .because("Input models should be named Command or Query");

@ArchTest
static final ArchRule results_should_follow_naming =
    classes()
        .that().resideInAPackage("..application..")
        .and().areRecords()
        .and().haveSimpleNameMatching(".*Result.*")
        .should().haveSimpleNameEndingWith("Result")
        .because("Output models should end with 'Result'");
```

**What a result may carry (`DCA-USE-015`).** A result is the use case's answer, not a handle on the model:
values, enriched models and read models may cross the boundary, aggregate roots and entities may not. The
check walks the record's components transitively — nested records, part records anywhere in the application
layer (`application/shared` included), and the type arguments of `List<T>`, `Optional<T>` and `Map<K,V>` — because part records are named
by content (`CartItemSummary`), not `*Result`, and would otherwise slip past a name-based selection:

```java
@ArchTest
static void results_should_not_expose_aggregate_roots_or_entities(JavaClasses classes) {
    var violations = classes.stream()
        .filter(c -> c.getSimpleName().endsWith("Result")
                  && c.getPackageName().contains(".application."))
        .flatMap(result -> identityBearingComponents(result).stream()
            .map(path -> result.getSimpleName() + " exposes " + path))
        .toList();

    assertThat(violations)
        .as("A result carries values, never aggregate roots or entities")
        .isEmpty();
}

// walks fields, record components and generic type arguments; recurses into records of the
// same package; reports the path to the first type assignable to AggregateRoot or Entity
private static List<String> identityBearingComponents(JavaClass result) { /* ... */ }
```

### 5. Port and Adapter Rules

Ordinary use cases do not invoke other use cases, whether directly, through an
input port, or through an application helper. Shared collaborators that do not call
operations remain valid. `DCA-USE-016` follows dependencies within the module's
application layer and reports `Caller -> Target [via Helper]`. Explicit coordination
uses a caller-side exception, for example
`dca.rule.DCA-USE-016.ignore=^com\.example\.module\.application\.coordinate\.CoordinatorUseCase -> `.
This permits the coordinator to invoke operations; it does not permit an operation
to invoke the coordinator, and `DCA-CYC-005` still detects coordination cycles,
including two operations inside the same feature. No coordinator marker is implied.
When a reliable exception cannot be expressed, use WARN with a recorded reason and
review the coordinator's transaction boundaries and partial-failure semantics manually.
Reflection, container lookups and calls through interfaces outside the InputPort
hierarchy also require manual review.

The input port describes the complete effective public instance surface (`DCA-USE-017`).
Declared and inherited business methods, unrelated-interface methods and public
properties/getters/setters must be in the input-port contract. Constructors, Object
members and compiler-generated members are exempt; a property accessor is not exempt
merely because it has a special runtime name. Ordinary, inherited and explicit
input-port implementations are valid. In .NET, `DCA-NET-003` separately validates
`IUseCase<TIn,TOut>.ExecuteAsync(input, CancellationToken)` returning `Task<T>` through
the interface map; it does not count declared public methods.

An output port belongs to the use case that alone uses it, or to `application/shared` once a second one
does (`DCA-USE-023`, experimental). The rule takes every output-port interface declared in a use case's
package — the package of an operation, as `DCA-USE-016` selects it, and everything below it — and reports
it when a class of another use case's package depends on it, naming the port, its use case and the others.
A port declared in one use case and used by another changes with a use case it does not belong to, and it
grows methods only the other one calls. Ports in `application/shared`, in a feature package or directly in
the application package are not selected; adapters do not count.

For every declared ACL interaction, the matching adapter must contain a class that
uses that upstream's channel contract and the declaring context's own domain or
application model (`DCA-MAP-008`). Two translators for different upstreams may share
an adapter package. Evidence for one upstream does not satisfy another interaction.
This identifies a structural translation site, without proving translation quality.


Verify proper implementation of hexagonal architecture.

```java
@ArchTest
static final ArchRule input_ports_should_be_interfaces =
    classes()
        .that().haveSimpleNameEndingWith("InputPort")
        .should().beInterfaces()
        .because("Input ports must be interfaces");

@ArchTest
static final ArchRule output_ports_should_be_interfaces =
    classes()
        .that().resideInAPackage("..application.shared..")
        .and().areNotRecords()  // Exclude nested result records
        .should().beInterfaces()
        .because("Output ports live in application packages and must be interfaces");

@ArchTest
static final ArchRule adapters_should_implement_ports =
    classes()
        .that().resideInAPackage("..adapter.outgoing..")
        .and().areNotInterfaces()
        .should().implement(OutputPort.class)  // If you have OutputPort marker
        .orShould().beAnnotatedWith("Component")
        .orShould().beAnnotatedWith("Repository")
        .because("Outbound adapters should implement output ports");

// A driving adapter drives the application *through its port*. Depending on the
// application package is not enough to express that: the use case class lives there
// too, so the rule below has to name the implementation and forbid it.
@ArchTest
static final ArchRule input_adapters_should_depend_on_input_ports_not_use_case_classes =
    noClasses()
        .that().resideInAPackage("..adapter.incoming..")
        .should().dependOnClassesThat(
            describe(
                "are use case implementations rather than input ports",
                javaClass -> !javaClass.isInterface() && javaClass.isAssignableTo(InputPort.class)))
        .because("Injecting the concrete use case couples the adapter to one realisation, "
            + "defeats the Dependency Inversion Principle the port exists for, and makes the "
            + "adapter untestable without the real use case and everything it depends on");

// An incoming adapter translates external input, calls an input port and formats its
// result. A domain service in its constructor means it derives business facts itself —
// the use case owns that collaboration and puts the outcome into the result. Outgoing
// adapters are deliberately not selected: repositories construct and reconstitute
// domain objects while implementing output ports.
@ArchTest
static final ArchRule incoming_adapters_should_not_depend_on_domain_services =
    noClasses()
        .that().resideInAPackage("..adapter.incoming..")
        .should().dependOnClassesThat().areAssignableTo(DomainService.class)
        .because("Injecting or invoking a domain service bypasses the application boundary; "
            + "the use case owns that collaboration and puts its outcome into the result");

@ArchTest
static final ArchRule adapters_should_not_depend_on_each_other =
    noClasses()
        .that().resideInAPackage("..adapter.incoming..")
        .should().dependOnClassesThat()
            .resideInPackage("..adapter.outgoing..")
        .andShould().dependOnClassesThat()
            .resideInPackage("..adapter.incoming..")
        .because("Adapters should not depend on each other directly");
```

**What a repository may hand back.** The often-quoted form of this rule is "repository methods
return Aggregate Roots". As a positive requirement it is wrong: a repository legitimately returns a
`boolean` from an `existsBy...`, a count, a page wrapper, or a Value Object composed for one use case
— Vernon's *use-case optimal query*. The invariant worth enforcing is the prohibition. A repository
must not hand out an Entity that is **not** an Aggregate Root, because a caller holding one can
mutate part of an aggregate without passing its root, and the root's invariants never run.

```java
@ArchTest
static void repositories_should_not_expose_non_root_entities(JavaClasses classes) {
    var violations = classes.stream()
        .filter(c -> c.isInterface() && c.isAssignableTo(Repository.class))
        .flatMap(repo -> repo.getMethods().stream())
        .flatMap(m -> typesInvolvedIn(m.getReturnType()).stream()
            .filter(t -> t.isAssignableTo(Entity.class) && !t.isAssignableTo(AggregateRoot.class))
            .map(t -> m.getFullName() + " exposes " + t.getName()))
        .toList();

    assertThat(violations).isEmpty();
}

// Recursive, because the forbidden type is almost never the raw return type.
private static List<JavaClass> typesInvolvedIn(JavaType type) {
    var involved = new ArrayList<JavaClass>();
    var erasure = type.toErasure();
    involved.add(erasure);
    erasure.tryGetComponentType().ifPresent(involved::add);
    if (type instanceof JavaParameterizedType p) {
        p.getActualTypeArguments().forEach(arg -> involved.addAll(typesInvolvedIn(arg)));
    } else if (type instanceof JavaWildcardType w) {
        w.getUpperBounds().forEach(bound -> involved.addAll(typesInvolvedIn(bound)));
    }
    return involved;
}
```

The traversal is the whole rule. A tempting shortcut — enumerate `List`, `Set` and `Collection` by
name and call `tryGetComponentType()` on the raw type — inspects nothing at all: that method resolves
**array** component types, so it returns empty for every collection. Add `Optional` to the name list
and `Map<K, List<X>>` still walks through. Walk the type arguments instead and there is no list to
keep current.

Note the type-parameter side needs no rule. `Repository<T extends AggregateRoot<T, ID>, ID extends Id>`
already makes a repository for a non-root entity a compile error.

**Repository vs. Store.** Both are output ports, but they promise different things: a `Repository`
manages an Aggregate Root's lifecycle (`save`, `delete`, invariants), a `Store` records or queries
operational data that has no aggregate lifecycle (`record`, `count`, `exists`) — it may look an
operational record up by key (`findById`); the difference is lifecycle, not lookup. Without rules the
distinction is doctrine only — a `*Store` can quietly grow a `save` and nothing fails.

```java
@ArchTest
static final ArchRule stores_should_extend_the_store_marker =
    classes()
        .that().areInterfaces()
        .and().haveSimpleNameEndingWith("Store")
        .and().doNotHaveSimpleName("Store")
        .should().beAssignableTo(Store.class)
        .andShould().notBeAssignableTo(Repository.class)
        .because("Repository is reserved for Aggregate Roots");

@ArchTest
static final ArchRule store_interfaces_should_be_shared_output_ports =
    classes()
        .that().areInterfaces()
        .and().areAssignableTo(Store.class)
        .and().doNotHaveSimpleName("Store")
        .should().resideInAPackage("..application.shared..")
        .because("A Store is an output port — the contract belongs to the application layer");

@ArchTest
static final ArchRule store_implementations_should_be_outgoing_adapters =
    classes()
        .that().areNotInterfaces()
        .and().areAssignableTo(Store.class)
        .should().resideInAPackage("..adapter.outgoing..")
        .because("Store implementations are outgoing adapters");
```

The fourth rule cannot be written as a fluent `ArchRule` — it inspects method names on the matched
interfaces, so it is expressed as a plain assertion:

```java
@ArchTest
static void stores_should_not_have_repository_methods(JavaClasses classes) {
    var violations = classes.stream()
        .filter(c -> c.isInterface()
                  && c.isAssignableTo(Store.class)
                  && !c.getSimpleName().equals("Store"))
        .flatMap(store -> store.getMethods().stream())
        .filter(m -> Set.of("save", "deleteById", "delete").contains(m.getName()))
        .map(m -> m.getFullName() + " — Repository semantics on a Store")
        .toList();

    assertThat(violations)
        .as("Stores use record/count/exists/lookup semantics, not save/delete")
        .isEmpty();
}
```

If a Store legitimately needs `save` or `delete`, the stored object has a lifecycle with invariants —
rename the port to `*Repository` and model the object as an Aggregate Root.

### 6. Shared Kernel Rules

Ensure Shared Kernel remains independent and minimal.

```java
// Contexts are discovered, not enumerated. Discovery needs the imported classes, so the
// rule is a method-style test — a static-field rule is built before any classes exist.
@ArchTest
static void shared_kernel_should_not_depend_on_any_context(JavaClasses classes) {
    noClasses()
        .that().resideInAPackage("..sharedkernel..")
        .should().dependOnClassesThat(
            resideInAnyPackage(boundedContextPatterns(classes))
                .and(not(resideInAPackage("..sharedkernel.."))))
        .because("Shared Kernel must be independent - no dependencies on bounded contexts")
        .check(classes);
}

// Every bounded context marks its root package once:
//
//   @BoundedContext
//   package com.company.project.order;
//
// The helper turns those markers into ArchUnit package patterns. A context added
// tomorrow is discovered on the next run — nothing to register.
private static String[] boundedContextPatterns(JavaClasses classes) {
    return StreamSupport.stream(classes.spliterator(), false)
        .filter(c -> c.getSimpleName().equals("package-info"))
        .filter(c -> c.isAnnotatedWith(BoundedContext.class))
        .map(c -> c.getPackageName() + "..")
        .distinct()
        .sorted()
        .toArray(String[]::new);
}

@ArchTest
static final ArchRule shared_kernel_should_not_use_frameworks =
    noClasses()
        .that().resideInAPackage("..sharedkernel..")
        .should().dependOnClassesThat()
            .resideInAnyPackage(
                "org.springframework..",
                "jakarta..",
                "javax..",
                "org.hibernate.."
            )
        .because("Shared Kernel must be framework-agnostic");

// Discovered, not enumerated: one rule per context, forbidding every other context.
// A context added tomorrow is covered without being registered here.
@ArchTest
static void bounded_contexts_should_not_depend_on_each_other(JavaClasses classes) {
    var contexts = List.of(boundedContextPatterns(classes));   // the helper defined above
    for (String source : contexts) {
        String[] others = contexts.stream().filter(c -> !c.equals(source)).toArray(String[]::new);
        if (others.length == 0) continue;
        noClasses()
            .that().resideInAPackage(source)
            .should().dependOnClassesThat().resideInAnyPackage(others)
            .allowEmptyShould(true)
            .because("Bounded contexts must not have direct dependencies on each other")
            .check(classes);
    }
}
```

**Three traps worth naming, because each produces a rule that can never fail.**

*Enumerating contexts.* `resideInAPackage("..order..")` versus a hand-written list of the other
three works until somebody adds a fifth context — which is then unguarded, silently. Discover the
contexts instead (a marker annotation on `package-info.java` is enough) and generate one rule per
context. The rule set then grows with the codebase.

*Excluding the shared kernel by pattern.* A shared kernel has its own `domain/` package, so
forbidding `..sharedkernel..` from depending on `..domain..` forbids it from using **its own**
`Money` and `ProductId`. The same cuts the other way: every context's domain must be able to reach
`sharedkernel.domain..`, so a per-context isolation rule must not treat the shared kernel as a
foreign context. Discovery solves this for free — the shared kernel carries a different marker than
a bounded context, so it never lands among the forbidden targets and needs no allow-list.

*Selecting by declaration.* If the isolation rule iterates over the *declared* contexts — the
packages that carry the marker — a module that owns `domain/`, `application/` and `adapter/` but
declares nothing is outside the rule twice over: its imports are never checked, and nobody is
forbidden to import its internals. It passes the whole suite for lack of a subject. Select
**structurally** instead: every package that owns a layer is a module, declared or not, and is both
a source and a forbidden target. What the marker decides is membership of the context map, not
whether the module is isolated. The allow-list is a package convention too — a module's `api/`
(synchronous, in-process) and `events/` (asynchronous) packages are the only part of it a neighbour's
adapter may depend on. Package names, not framework annotations, so the rule holds without any
module system on the class path, and a module that deliberately is *not* a bounded context (one that
borrows a foreign system's language, say) needs no declaration to be governed.

*And use `dependOnClassesThat`, never `accessClassesThat`.* ArchUnit counts an access as a method
call or field access. A field, parameter or record component of a forbidden type is a dependency,
not an access, so an isolation rule written with `accessClassesThat` stays green while a class holds
the forbidden type outright.

### 7. Cyclic Dependency Rules

Detect and prevent circular dependencies.

```java
@ArchTest
static final ArchRule no_cycles_in_packages =
    slices()
        .matching("com.company.project.(*)..")
        .should().beFreeOfCycles()
        .because("Cyclic dependencies make code hard to understand and maintain");

@ArchTest
static final ArchRule no_cycles_between_bounded_contexts =
    slices()
        .matching("com.company.project.(*).(*)..")   // every context, not a fixed list
        .should().beFreeOfCycles()
        .because("Bounded contexts should not have cyclic dependencies");

// Inside one context: the packages directly below application/ — the features in a grouped layout
// (application/{feature}/{usecase}), the use cases in a flat one — must not depend on each other in
// a circle. application/shared is the context-wide port package and is not a slice. Catalog: DCA-CYC-005.
@ArchTest
static final ArchRule no_cycles_between_features =
    slices()
        .matching("com.company.project.order.application.(*)..")
        .ignoreDependency(alwaysTrue(), resideInAPackage("..application.shared.."))
        .should().beFreeOfCycles()
        .because("A cycle between two features means the grouping does not carry its weight");
```

A second structural rule keeps the feature level legible: within one module the use-case packages use *one*
depth — all `application.<usecase>` or all `application.<feature>.<usecase>` — never a mixture, and never a
use case directly in `application` or nested deeper than a feature (`DCA-USE-014`). Both rules check package
shape only; they infer nothing about bounded contexts or aggregate ownership.


### 8. Context Map Rules

Context relationships are declared on each context's `package-info.java` (`@Upstream`,
`@ExternalUpstream`, `@Partnership`). Because the declarations are plain annotations, ArchUnit can
check them against the real dependency graph — the context map becomes *executable*.

```java
@Test
void implemented_upstreams_are_backed_by_code() {
    for (var context : boundedContextPackages()) {
        for (Upstream upstream : packageAnnotations(context, Upstream.class)) {
            if (upstream.status() != Upstream.Status.IMPLEMENTED) continue;   // PLANNED is exempt
            String target = contextPackage(upstream.context());
            classes().that().resideInAPackage(context + "..")
                .should().dependOnClassesThat().resideInAPackage(target + "..")
                .because("Context '" + context + "' declares @Upstream(" + upstream.context()
                    + ") as IMPLEMENTED — a declaration without a dependency is stale; mark it PLANNED or remove it")
                .check(classes);
        }
    }
}

@Test
void cross_context_dependencies_require_a_declaration() {
    for (var context : boundedContextPackages()) {
        Set<String> declared = declaredUpstreamsAndPartners(context);
        for (var other : boundedContextPackages()) {
            if (other.equals(context) || declared.contains(other)) continue;
            noClasses().that().resideInAPackage(context + "..")
                .should().dependOnClassesThat().resideInAPackage(other + "..")
                .because("Context '" + context + "' depends on '" + other
                    + "' without declaring it — add @Upstream(context = ..., translation = ..., via = ...)")
                .check(classes);
        }
    }
}

@Test
void conformist_contract_types_never_reach_the_domain() {
    for (var context : boundedContextPackages()) {
        for (Upstream upstream : packageAnnotations(context, Upstream.class)) {
            if (upstream.translation() != Upstream.Translation.CONFORMIST) continue;
            noClasses().that().resideInAPackage(context + ".domain..")
                .should().dependOnClassesThat().resideInAPackage(contextPackage(upstream.context()) + "..")
                .because("Conformism does not suspend domain purity — the domain layer stays free of upstream types")
                .check(classes);
        }
    }
}
```

The full set also verifies that declarations are well-formed (target exists, never self,
unique per channel), that `@Partnership` is symmetric, that Anti-Corruption-Layer contract types stay
inside the translating adapter, and — when Spring Modulith is used — that `@Upstream` declarations and
`allowedDependencies` agree. A companion test renders `docs/architecture/context-map.md` (table + Mermaid) from the
same annotations, so the diagram can never contradict the code.

`packageAnnotations()` reads repeatable annotations from the `package-info` class:

```java
static <T extends Annotation> List<T> packageAnnotations(String packageName, Class<T> type) {
    try {
        return List.of(Class.forName(packageName + ".package-info").getAnnotationsByType(type));
    } catch (ClassNotFoundException e) {
        return List.of();
    }
}
```

### 9. Error Handling Rules

A failure of an inner layer has its own type, and the type says which layer owns the failure: a broken rule of
the model extends `DomainException`, a failure a use case throws extends `UseCaseException`, a failure an output
port declares extends `OutputPortException`. The base types come from the building blocks, so a rule can select
on them. An expected refusal returned as a case
of a sealed result is no exception, and these rules do not select it; the compiler checks that every switch
answers it.

```java
// Every exception the domain layer declares extends the model's base type. Catalog: DCA-ERR-001.
@ArchTest
static final ArchRule domain_exceptions_extend_the_domain_base_type =
    classes().that().resideInAPackage("..domain..")
        .and().areAssignableTo(Throwable.class)
        .and().areNotAssignableFrom(DomainException.class)
        .should().beAssignableTo(DomainException.class)
        .because("A failure the model raises is a broken business rule and says so through its type");

// A subtype lives in the layer whose failure it names. Catalog: DCA-ERR-002.
@ArchTest
static final ArchRule domain_exceptions_reside_in_the_domain_layer =
    classes().that().areAssignableTo(DomainException.class)
        .and().resideOutsideOfPackage("dev.domaincentric.dca.buildingblocks..")
        .should().resideInAPackage("..domain..")
        .because("The base type states which layer owns the failure");

// No container, persistence or protocol metadata on an inner-layer failure. Catalog: DCA-ERR-004.
@ArchTest
static final ArchRule failures_carry_no_framework_metadata =
    noClasses().that().areAssignableTo(DomainException.class)
        .or().areAssignableTo(UseCaseException.class)
        .should().beAnnotatedWith(ResponseStatus.class)
        .because("@ResponseStatus on a domain exception is the adapter's decision taken in the domain layer");

// The name says what went wrong, not what the caller should be told. Catalog: DCA-ERR-005.
@ArchTest
static final ArchRule failure_names_stay_in_the_language_of_their_layer =
    noClasses().that().areAssignableTo(DomainException.class)
        .or().areAssignableTo(UseCaseException.class)
        .should().haveSimpleNameEndingWith("Error")
        .orShould().haveSimpleNameContaining("Http")
        .because("A failure named after a transport concept decides the answer in a layer that does not know "
            + "the protocol");
```

The catalog states these as `DCA-ERR-001` … `DCA-ERR-005`, plus `DCA-ERR-003` for the application layer's own
base type: an exception declared in an application package extends `UseCaseException`, and a `DomainException`
subtype declared there is reported too, because a failure of the model belongs to the model.

`DCA-ERR-006` is one of the set's diagnostics. It lists incoming adapter packages that drive an input port and
name neither base type, and it never fails the build. That is as far as static analysis reaches: **a `throw` and
a `catch` are not part of the import model.** Whether a specific refusal should have been a domain exception,
and whether an adapter catches `Exception` around a use-case call, no rule can decide. A package on the
diagnostic's list is not a finding by itself — an event consumer whose failed reaction belongs to the delivery
machinery's retry is a good answer — but each entry should have one. An adapter that answers every refusal by a
switch over a sealed result names neither base type either, and appears on the list; its answer is the switch.

`DCA-ERR-008` is a diagnostic for the same reason: it lists every sealed result with no case marked `Refusal`.
A sealed result of successes alone — `Sent | AlreadySent` — is correct and stays on the list with that answer;
one whose refusing case is unmarked would commit where a thrown refusal rolled back, and its answer is the marker.

---

## Complete Test Suites

### Suite 1: Layer Dependency Test

```java
package com.company.project.architecture;

import com.tngtech.archunit.core.importer.ImportOption;
import com.tngtech.archunit.junit.AnalyzeClasses;
import com.tngtech.archunit.junit.ArchTest;
import com.tngtech.archunit.lang.ArchRule;

import static com.tngtech.archunit.library.Architectures.layeredArchitecture;

/**
 * Verifies layer dependency rules for Domain-Centric Architecture.
 */
@AnalyzeClasses(packages = "com.company.project", importOptions = ImportOption.DoNotIncludeTests.class)
public class LayerDependencyTest {

    @ArchTest
    static final ArchRule layered_architecture_is_respected =
        layeredArchitecture()
            .consideringAllDependencies()

            .layer("Domain").definedBy("..domain..")
            .layer("Application").definedBy("..application..")
            .layer("Adapter").definedBy("..adapter..")
            .layer("Infrastructure").definedBy("..infrastructure..")
            .layer("SharedKernel").definedBy("..sharedkernel..")

            .whereLayer("Domain").mayOnlyAccessLayers("SharedKernel")
            .whereLayer("Application").mayOnlyAccessLayers("Domain", "SharedKernel")
            .whereLayer("Adapter").mayOnlyAccessLayers("Application", "Domain", "SharedKernel")
            .whereLayer("Infrastructure").mayAccessAnyLayer()
            .whereLayer("SharedKernel").mayNotAccessAnyLayer()

            .because("Dependencies must follow Domain-Centric Architecture rules");
}
```

### Suite 2: Framework Independence Test

```java
package com.company.project.architecture;

import com.tngtech.archunit.core.importer.ImportOption;
import com.tngtech.archunit.junit.AnalyzeClasses;
import com.tngtech.archunit.junit.ArchTest;
import com.tngtech.archunit.lang.ArchRule;

import static com.tngtech.archunit.lang.syntax.ArchRuleDefinition.*;

/**
 * Ensures domain and application remain framework-independent.
 */
@AnalyzeClasses(packages = "com.company.project", importOptions = ImportOption.DoNotIncludeTests.class)
public class FrameworkIndependenceTest {

    @ArchTest
    static final ArchRule domain_is_framework_independent =
        noClasses()
            .that().resideInAPackage("..domain..")
            .should().dependOnClassesThat()
                .resideInAnyPackage(
                    "org.springframework..",
                    "jakarta..",
                    "javax..",
                    "org.hibernate.."
                );

    @ArchTest
    static final ArchRule domain_does_not_use_jpa =
        noMethods()
            .that().areDeclaredInClassesThat().resideInAPackage("..domain..")
            .should().beAnnotatedWith("jakarta.persistence.Entity")
            .orShould().beAnnotatedWith("jakarta.persistence.Id");

    @ArchTest
    static final ArchRule shared_kernel_is_framework_independent =
        noClasses()
            .that().resideInAPackage("..sharedkernel..")
            .should().dependOnClassesThat()
                .resideInAnyPackage("org.springframework..", "jakarta..", "javax..");
}
```

### Suite 3: DDD Pattern Test

```java
package com.company.project.architecture;

import com.company.project.sharedkernel.domain.marker.*;
import com.tngtech.archunit.core.importer.ImportOption;
import com.tngtech.archunit.junit.AnalyzeClasses;
import com.tngtech.archunit.junit.ArchTest;
import com.tngtech.archunit.lang.ArchRule;

import static com.tngtech.archunit.lang.syntax.ArchRuleDefinition.*;

/**
 * Verifies DDD tactical patterns are correctly implemented.
 */
@AnalyzeClasses(packages = "com.company.project", importOptions = ImportOption.DoNotIncludeTests.class)
public class DddPatternTest {

    @ArchTest
    static final ArchRule value_objects_are_immutable =
        classes()
            .that().implement(Value.class)
            .should().haveOnlyFinalFields()
            .because("Value Objects must be immutable");

    @ArchTest
    static final ArchRule domain_events_are_immutable =
        classes()
            .that().implement(DomainEvent.class)
            .should().haveOnlyFinalFields()
            .because("Domain Events represent past facts and must be immutable");

    // The Entity marker already declares id(), so requiring the method checks what the
    // compiler enforces. What is worth checking is that the identity is a value object:
    // a field whose *type* implements the Id marker. Matching on a field *name* ending in
    // "id" accepts valid, paid and uuid, and passes an entity that has no identity at all.
    @ArchTest
    static void entities_should_have_an_identity_field(JavaClasses classes) {
        var violations = classes.stream()
            .filter(c -> c.isAssignableTo(Entity.class) && !c.isInterface() && !c.getModifiers().contains(ABSTRACT))
            .filter(c -> c.getAllFields().stream().noneMatch(f -> f.getRawType().isAssignableTo(Id.class)))
            .map(JavaClass::getName)
            .toList();

        assertThat(violations)
            .as("Entities must hold their identity as a field typed as an Id value object")
            .isEmpty();
    }

    @ArchTest
    static final ArchRule aggregates_are_in_domain_model =
        classes()
            .that().implement(AggregateRoot.class)
            .should().resideInAPackage("..domain.model..")
            .because("Aggregates belong in the domain model");
}
```

### Suite 4: Naming Convention Test

```java
package com.company.project.architecture;

import com.tngtech.archunit.core.importer.ImportOption;
import com.tngtech.archunit.junit.AnalyzeClasses;
import com.tngtech.archunit.junit.ArchTest;
import com.tngtech.archunit.lang.ArchRule;

import static com.tngtech.archunit.lang.syntax.ArchRuleDefinition.*;

/**
 * Enforces naming conventions across the codebase.
 */
@AnalyzeClasses(packages = "com.company.project", importOptions = ImportOption.DoNotIncludeTests.class)
public class NamingConventionTest {

    @ArchTest
    static final ArchRule input_ports_follow_naming =
        classes()
            .that().areInterfaces()
            .and().resideInAPackage("..application..")
            .and().haveSimpleNameEndingWith("InputPort")
            .should().bePublic()
            .because("Input ports should be public interfaces");

    @ArchTest
    static final ArchRule repositories_follow_naming =
        classes()
            .that().areInterfaces()
            .and().haveSimpleNameEndingWith("Repository")
            .should().resideInAPackage("..application..")
            .because("Repository interfaces belong in application layer");

    @ArchTest
    static final ArchRule use_cases_follow_naming =
        classes()
            .that().areNotInterfaces()
            .and().haveSimpleNameEndingWith("UseCase")
            .should().resideInAPackage("..application..")
            .because("Use cases belong in application layer");
}
```

---

## Context-Specific Rule Sets

Not every bounded context warrants the full rule set. A core context with a rich domain model benefits from all tactical rules; a simple supporting context (lookup data, basic admin CRUD) implemented as transaction script or active record would only fight rules written for aggregates it does not have.

**Approach:** Each context declares its pattern style in an ADR:

- **Domain-model contexts** — full tactical rule set: framework-free domain, aggregate rules, value-object immutability, domain-event immutability, etc.
- **Transaction-script contexts** — structural baseline only: layer dependencies, no package cycles, bounded-context isolation

Scope the tactical rules to the declared domain-model contexts:

```java
// Contexts that committed to a rich domain model (per ADR).
// Transaction-script contexts (e.g., backoffice) are intentionally absent.
private static final String[] DOMAIN_MODEL_CONTEXTS = {
    "..order.domain..",
    "..pricing.domain..",
    "..inventory.domain.."
};

@ArchTest
static final ArchRule value_objects_in_domain_model_contexts_are_immutable =
    classes()
        .that().resideInAnyPackage(DOMAIN_MODEL_CONTEXTS)
        .and().implement(Value.class)
        .should().haveOnlyFinalFields()
        .because("Domain-model contexts committed to immutable Value Objects (see ADR)");
```

The structural baseline (layer dependencies, cycles, context isolation) still applies to **every** context — only the tactical DDD rules are scoped.

---

## Adoption Path (Tiers)

Introduce rules in tiers, ordered by how statically verifiable and how settled each rule is — not all at once.

### Tier 1 — Enforce Immediately

Fully static, high consensus, no project-specific conventions needed:

- Dependencies point inward; domain layer is framework-free
- No package cycles
- Bounded-context isolation (no direct cross-context imports)
- Aggregates reference other aggregates by ID only
- Repository interface/implementation split (interface in application, implementation in adapter)
- Transactions only in the application layer
- No remote-capable output port called inside a `@Transactional` use case (only `Repository`, `Store`, event publishers, `TransactionBoundary`)
- Value-object immutability
- Controllers never reach repositories directly
- Exceptions of the domain and application layer extend the base type of their layer and reside there

### Tier 2 — Needs Project Conventions

Verifiable only after the team agrees on marker interfaces/annotations and a package contract:

- DTO boundaries (adapters do not leak domain objects outward)
- Published-language / integration-event rules
- No public setters in domain classes
- No injected repositories or services inside aggregates
- Event shape and publishing rules
- Naming conventions

### Tier 3 — Warning-Level Fitness Functions

Trends to observe, not pass/fail gates — report instead of failing the build (the *severity* dial in
[Tuning the Rule Catalog](#tuning-the-rule-catalog)):

- Component size (classes per context or package)
- Coupling metrics: instability, abstractness, distance from the main sequence (ArchUnit metrics API, `com.tngtech.archunit.library.metrics`)
- Naming heuristics (e.g., flagging `*Helper` or `*Util` classes in the domain)

### Not Statically Testable

Some rules cannot be expressed as static checks at all. They belong in ADRs and review checklists:

- Aggregates designed around true invariants, not data convenience
- One aggregate modified per transaction
- Saga / process-manager design
- Pattern selection per context (domain model vs transaction script) — see [Context-Specific Rule Sets](#context-specific-rule-sets)
- Whether a refusal should have been a domain exception rather than an argument guard, and whether an incoming
  adapter catches too widely — a `throw` and a `catch` are not in the import model

---

## Tuning the Rule Catalog

Whether the rules are hand-written or come from a rule library, a team adopting them on an existing
code base needs four dials. Without them the rule set is an all-or-nothing proposition, and a single
rule a team disagrees with is enough to make them abandon the whole thing.

| Dial | What it does | When to use it |
|------|--------------|----------------|
| **Scope** | run only some rule sets or rule ids | staged adoption — start with cycles and layer dependencies |
| **Severity** | report a violation without failing the build | a rule the team has committed to but not yet satisfied |
| **Exceptions** | tolerate individual violations of an otherwise enforced rule | one legacy package, generated code, a documented carve-out |
| **Baseline** | accept today's violations, fail only on new ones | large existing code bases, rule by rule |

Two properties matter more than the mechanism:

1. **A lowered rule stays visible.** Deleting a test for a rule the team decided against loses the
   decision. Reporting the rule as skipped, together with the reason, keeps it in the run and in the
   report where the next reader will find it.
2. **A typo must fail.** Configuration that silently ignores an unknown rule id will eventually leave
   a rule enforced that someone believes is switched off. Identifiers are therefore written in full
   (`DCA-NAM-002`, never the abbreviated `NAM-002`), and an unknown one aborts the run.

The library implements this as `DcaRuleSelection` — overridden in the test class — plus, for teams
that would rather not touch test code, a `dca-archunit.properties` file on the test class path:

```java
class ArchitectureTest extends DcaArchitectureTest {
    @Override
    protected DcaRuleSelection additionalSelection() {
        return DcaRuleSelection.all()
            .onlySets("cycles", "layered", "hexagonal")             // scope
            .excluding("DCA-NAM-002", "no DI framework in this project")   // off, with the reason
            .warning("DCA-TAC-009", "value objects are being made final")  // reported, does not fail
            .ignoringViolationsMatching("DCA-STR-003", ".*legacy.*")       // documented exception
            .frozen("DCA-ONI-002")                                         // baseline
            .withFreezeStore(Path.of("arch/frozen"));
    }
}
```

```properties
dca.rules.sets              = cycles,layered,hexagonal
dca.rules.off               = DCA-NAM-002
dca.rule.DCA-NAM-002.reason = no DI framework in this project
dca.rules.warn              = DCA-TAC-009
dca.rules.warn.sets         = naming
dca.rule.DCA-STR-003.ignore = .*legacy.*
dca.rule.DCA-STR-003.ignore.1 = Generated.{1,3}Client
dca.rules.freeze            = DCA-ONI-002
dca.rules.freeze.store      = arch/frozen
```

Both sources combine: the file is the base, `additionalSelection()` is merged on top, and the later
entry wins per rule id. Override `additionalSelection()`, not `selection()` — the latter *replaces*
the file. A lowered or excluded rule stays in the report, marked with the reason. The .NET library reads
the same file next to the test assembly; it has no `freeze` dial (see [.NET: ArchUnitNET](#net-archunitnet)).

An `ignore` value is one regular expression as written — commas are part of it — and a second
exception for the same rule uses an indexed key (`.ignore.1`, `.ignore.2`, …). Lists of rule ids and
set names are comma-separated.

With hand-written rules the same dials exist in cruder form: scope is which test classes you keep,
severity is a rule you evaluate and log instead of asserting, exceptions are extra `and()` predicates
or ArchUnit's `archunit_ignore_patterns.txt`, and the baseline is `FreezingArchRule` (see
[Freeze Violations for Legacy Code](#4-freeze-violations-for-legacy-code)).

**What none of the dials should be used for:** hiding a rule that is genuinely violated in new code.
Every lowered rule carries a reason, and the reason is the thing worth reviewing.

### Experimental rules

A rule the library ships before it is reviewed is **experimental**: it keeps the id and the set it will
have once released, and it does not run unless the project opts in.

```java
return DcaRuleSelection.all().withExperimental();   // in additionalSelection(); .NET: WithExperimental()
```

```properties
dca.rules.experimental = true
```

Without the opt-in an experimental rule is listed as not run. With it, the rule runs like any other and
the remaining dials apply to it. That is also where it binds: a reviewer or a coding agent treats an
experimental rule as binding only in a project that opted in; elsewhere it is information — never a
finding and never a reason to change code. Releasing the rule changes its maturity and nothing else, so a
project that opted in keeps its configuration, and every exclusion or warning on that id stays valid.

---

## Best Practices

### 1. Organize Tests by Category

Create separate test classes for different rule categories:
- `LayerDependencyTest` - Layer dependency rules
- `FrameworkIndependenceTest` - Framework usage rules
- `DddPatternTest` - DDD pattern implementation
- `NamingConventionTest` - Naming standards
- `PortAdapterTest` - Hexagonal architecture rules

### 2. Use Descriptive Test Names and Messages

```java
// ❌ Bad - Vague
@ArchTest
static final ArchRule rule1 =
    noClasses().that().resideInAPackage("..domain..").should().dependOnClassesThat()...;

// ✅ Good - Descriptive
@ArchTest
static final ArchRule domain_should_not_depend_on_infrastructure =
    noClasses()
        .that().resideInAPackage("..domain..")
        .should().dependOnClassesThat().resideInPackage("..infrastructure..")
        .because("Domain must remain independent of infrastructure concerns");
```

### 3. Start Simple, Add Rules Incrementally

Don't try to add all rules at once:
1. Start with basic layer dependency rules
2. Add framework independence rules
3. Add DDD pattern rules
4. Add naming convention rules
5. Add custom business-specific rules

### 4. Freeze Violations for Legacy Code

If adding ArchUnit to an existing codebase with violations:

```java
@ArchTest
static final ArchRule domain_is_framework_independent =
    FreezingArchRule.freeze(
        noClasses()
            .that().resideInAPackage("..domain..")
            .should().dependOnClassesThat().resideInAnyPackage("org.springframework..")
    );
```

This allows you to:
- Prevent new violations
- Fix existing violations incrementally
- Track progress over time

Freezing needs a single `ArchRule` to build the baseline from. A check that iterates — one rule per
bounded context, say — has no single rule to freeze; lower it to a warning instead (see
[Tuning the Rule Catalog](#tuning-the-rule-catalog)).

### 5. Exclude Generated Code

```java
@AnalyzeClasses(
    packages = "com.company.project",
    importOptions = {
        ImportOption.DoNotIncludeTests.class,
        ImportOption.DoNotIncludeJars.class
    }
)
```

Or create custom import options:

```java
public class DoNotIncludeGenerated implements ImportOption {
    @Override
    public boolean includes(Location location) {
        return !location.contains("/generated/");
    }
}
```

---

## CI/CD Integration

### Maven Integration

ArchUnit tests run automatically with:
```bash
mvn clean verify
```

### Gradle Integration

```bash
./gradlew test
```

### GitHub Actions Example

```yaml
name: Architecture Tests

on: [push, pull_request]

jobs:
  architecture-tests:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - name: Set up JDK 17
        uses: actions/setup-java@v3
        with:
          java-version: '17'
          distribution: 'temurin'
      - name: Run Architecture Tests
        run: mvn test -Dtest=*ArchitectureTest
```

### GitLab CI Example

```yaml
architecture-tests:
  stage: test
  script:
    - mvn test -Dtest=*ArchitectureTest
  only:
    - merge_requests
    - main
```

## The Rule Suite's Output

A test report says that a rule failed; it does not say, in a form a tool can rely on, which rule,
in which file, on which line, nor which rules ran at all. Every implementation of the rule suite
therefore writes two documents with one meaning in every language: `rules.json`, the catalog
(what the rules are), and a SARIF file after each run (what this run checked and found). A reader
— a CI step, a code-scanning view, a delivery pipeline — reads these two and never parses a test
report, a build file or a message text.

### `rules.json` — the catalog

Generated from the rule code and shipped beside the library. One object:

| Field | Meaning |
|-------|---------|
| `library` | the implementation's name, the same string as `tool.driver.name` in its SARIF |
| `version` | the release the rule texts belong to |
| `rules[]` | every rule of the catalog, in catalog order |
| `retired[]` | identities no longer in use: `id`, `reason`, `replacement`, `since` |
| `layout` | where present: the layout vocabulary the implementation reads (layers, modules, suffixes) |

Each entry of `rules[]`:

| Field | Values | Meaning |
|-------|--------|---------|
| `id` | `DCA-<SET>-<NNN>` | the identity, the same in every language; never reused |
| `set` | `layered`, `hexagonal`, `tactical`, … | the rule set it belongs to |
| `title`, `rationale`, `selects`, `checks` | text | what it demands, why, what it looks at, what it requires |
| `status` | `enforced` · `informational` · `n/a` | a violation fails the run · an observation that never fails · not applicable in this language |
| `maturity` | `released` · `experimental` | runs by default · runs only where the configuration opts in |
| `freezable` | boolean, where present | whether today's violations can be accepted as a baseline |
| `implementation` | language name, where present | which implementation the texts describe |
| `category`, `enforcement`, `implemented` | where present | how a language without a class model checks the rule |

Fields beyond these may appear; a reader ignores what it does not know.

### SARIF — one run, every rule, every violation

After it has evaluated the rules — on a green run as well, because which rules ran is part of the
answer — the suite writes one [SARIF 2.1.0](https://docs.oasis-open.org/sarif/sarif/v2.1.0/sarif-v2.1.0.html)
file with exactly one run:

```json
{
  "$schema": "https://json.schemastore.org/sarif-2.1.0.json",
  "version": "2.1.0",
  "runs": [{
    "tool": { "driver": {
      "name": "dca-archunit", "version": "0.15.0",
      "rules": [{
        "id": "DCA-HEX-006",
        "shortDescription": { "text": "Output ports must be interfaces" },
        "fullDescription": { "text": "…the rationale…" },
        "defaultConfiguration": { "enabled": true, "level": "error" },
        "properties": { "set": "hexagonal", "maturity": "released", "status": "enforced", "state": "enabled" }
      }]
    }},
    "originalUriBaseIds": { "PROJECTROOT": { "uri": "file:///work/shop/" } },
    "invocations": [{
      "executionSuccessful": true,
      "ruleConfigurationOverrides": [{
        "descriptor": { "id": "DCA-TAC-009", "index": 41 },
        "configuration": { "enabled": true, "level": "warning" }
      }]
    }],
    "results": [{
      "ruleId": "DCA-HEX-006", "ruleIndex": 12, "level": "error",
      "message": { "text": "Class <com.acme.order.application.port.out.OrderStore> is not an interface" },
      "locations": [{ "physicalLocation": {
        "artifactLocation": { "uri": "src/main/java/com/acme/order/application/port/out/OrderStore.java", "uriBaseId": "PROJECTROOT" },
        "region": { "startLine": 7 }
      }}]
    }]
  }]
}
```

**`tool.driver`** — `name` and `version` are those of `rules.json`. `rules` lists *every* rule of
the catalog, whether it ran or not, in catalog order, so `ruleIndex` is a rule's position there.
Each descriptor carries `id` (the DCA id), `shortDescription.text` (the title),
`fullDescription.text` (the rationale), and `properties.set`, `properties.maturity` and
`properties.status` with the meanings of `rules.json`; a not-applicable rule has no maturity, so its
descriptor carries none.

**A rule's state in this run** is `properties.state` on its descriptor — the one field a reader
needs to tell what ran:

| `state` | Meaning |
|---------|---------|
| `enabled` | the rule was evaluated in this run (at error or lowered to a warning) |
| `disabled` | the configuration left it out: a set or id outside the scope, or switched off |
| `experimental-off` | an experimental rule in scope that ran only with the opt-in, which this run did not give |
| `not-applicable` | the rule has no implementation in this language (`status: n/a`) |

The same is expressed the way SARIF itself does it, for tools that know nothing of DCA:
`defaultConfiguration` is the catalog's default (`enabled` false for experimental and
not-applicable rules; `level` `note` for an informational rule, `error` otherwise), and
`invocations[0].ruleConfigurationOverrides` holds one entry for every rule whose configuration in
this run differs from that default — `enabled` for a rule switched on or off, `level` for a rule
lowered to a warning. `properties.reason` carries the reason the configuration recorded for a
disabled or lowered rule, where there is one.

**`results`** — one per violation, never one per rule:

- `ruleId` is the DCA id and `ruleIndex` its descriptor's position.
- `level` says what the violation did to this run: `error` — it fails the run (a rule at its
  default severity, an opted-in experimental rule included); `warning` — reported, the run stays
  green (a rule the configuration lowered to a warning); `note` — an observation of an
  informational rule. The rule's maturity is on its descriptor, not in the level.
- `message.text` is the violation as the suite reports it, one violation per message, without the
  `[DCA-…]` prefix the console report adds — the id is in `ruleId`. Where the console line begins
  with its place (`src/…/order.py:30: …`), the text keeps it; a reader takes the place from
  `locations`, never from the text.
- A rule that could not be evaluated as configured — a selection that matched nothing where the
  configuration forbids it, a rule that crashed — is one `error` result without `locations`, so a
  red run is explained in the file.
- `locations[0].physicalLocation.artifactLocation.uri` is the source file, relative to the project
  root and written with `/`, with `uriBaseId: "PROJECTROOT"`; `run.originalUriBaseIds.PROJECTROOT`
  names the root as an absolute `file:` URI. `region.startLine` is given where the implementation
  knows the line (an access, a call, a member, a declaration in source); where it knows only the
  type, the location names the file without a region. A violation that belongs to no file — a
  missing module declaration, a configuration error — has no `locations`.
- `invocations[0].executionSuccessful` is `true` whenever the suite ran to the end; violations do
  not make it `false`.

**The project root** is, in this order: the configured root; the nearest directory at or above the
run's start directory that holds `.git`; the start directory itself. The start directory is the
build's working directory for Java and Python, the test project's directory for .NET and the
workspace directory for Rust.

### Where the file goes

| Implementation | Default path | Configured by |
|----------------|--------------|---------------|
| Java, Gradle | `build/dca/rules.sarif`, relative to the module | `dca.sarif.path`, `dca.sarif.root`, `dca.sarif.enabled` in `dca-archunit.properties` |
| Java, Maven | `target/dca/rules.sarif` (chosen when the module has a `pom.xml` and no Gradle build) | the same |
| .NET | `TestResults/dca/rules.sarif`, relative to the test project | `dca.sarif.path`, `dca.sarif.root`, `dca.sarif.enabled` in the rule selection file beside the tests |
| Rust | `target/dca/rules.sarif` in the workspace (`CARGO_TARGET_DIR` respected) | `sarif-path`, `sarif-root`, `sarif` in the workspace's `[workspace.metadata.dca]` |
| Python | `.dca/rules.sarif`, relative to the directory of `pyproject.toml` | `sarif-path`, `sarif-root`, `sarif` in `[tool.dca]` |

A relative configured path resolves against the start directory. Writing is on by default; `false`
switches it off. Two environment variables beat any file, in every language: `DCA_SARIF` — a path
to write to, or `off` to write nothing — and `DCA_SARIF_ROOT`. The file is replaced on every run,
and the directory is created when it is missing.

Because the shape is SARIF, any tool that writes SARIF — a compiler's analyzers, a linter — is a
rule suite to the same reader, and a code-scanning service shows the DCA violations in place.

---

## Common Pitfalls and Solutions

### Pitfall 1: Tests Failing for Test Code

**Problem:** ArchUnit analyzes test code and finds violations

**Solution:** Exclude tests from analysis
```java
@AnalyzeClasses(
    packages = "com.company.project",
    importOptions = ImportOption.DoNotIncludeTests.class
)
```

### Pitfall 2: Too Many Rules at Once

**Problem:** Adding all rules to legacy codebase causes hundreds of failures

**Solution:** Use `FreezingArchRule` or add rules incrementally
```java
@ArchTest
static final ArchRule frozen_rule =
    FreezingArchRule.freeze(your_rule_here);
```

### Pitfall 3: False Positives from Generated Code

**Problem:** Generated classes (e.g., from Lombok, MapStruct) violate rules

**Solution:** Create custom import option to exclude generated code
```java
public class ExcludeGenerated implements ImportOption {
    @Override
    public boolean includes(Location location) {
        return !location.contains("/generated/") &&
               !location.contains("/lombok/");
    }
}
```

### Pitfall 4: Package Patterns Not Matching

**Problem:** Rule doesn't catch violations due to incorrect package pattern

**Solution:** Use `..` for any number of subpackages
```java
// ❌ Wrong - matches only direct children
"com.company.project.domain"

// ✅ Right - matches any depth
"..domain.."
```

### Pitfall 5: Slow Test Execution

**Problem:** ArchUnit tests take too long to run

**Solution:**
- Cache imported classes
- Split into multiple test classes
- Run architecture tests separately in CI pipeline

---

## Additional Resources

- **ArchUnit User Guide:** https://www.archunit.org/userguide/html/000_Index.html
- **ArchUnit Examples:** https://github.com/TNG/ArchUnit-Examples
- **Domain-Centric Architecture:** [../README.md](../README.md)
- **Quick Reference:** [../architecture/quick-reference.md](../architecture/quick-reference.md)

---

**Next Steps:**
1. Add ArchUnit dependency to your project
2. Create basic `ArchitectureTest` class
3. Start with layer dependency rules
4. Run tests and fix violations
5. Add more rules incrementally
6. Integrate into CI/CD pipeline

**Remember:** ArchUnit is a tool to help enforce architectural decisions. The rules should reflect your team's agreed-upon architecture, not arbitrary constraints.

## Catalog kinds and retired identities (2026-09-09)

Catalog entries distinguish enforced rules from informational diagnostics: LAY-001, STR-001, STR-010, MAP-013,
ERR-006, and Java NAM-002. Test runners and generated catalogs report both counts separately. Informational entries do
not prove architectural correctness or runtime wiring. `kind()` / `Kind` is explicit metadata, independent of severity.

Retired ids are never reused: MAP-003 delegates normalized-name collision handling to the context-map renderer;
ADV-003 is covered by ADV-001's immutable-shape check; TAC-022 is covered by TAC-008..012 for value models,
with enrichment guidance in the guide/catalog. `DcaRules.retired()` / `Retired()` retain reason, replacement and
version. Properties exclusions/severity settings and programmatic exclusions using these ids keep loading and
are reported as retired. Unknown ids still fail. The change is intentional in unreleased 0.4.0 for 0.3.0 consumers.

USE-001 retains consumer redeclaration coverage; LAY-005 checks imported consumer implementations in the reserved
building-blocks output-port namespace/package. An imported original interface passes. Name-discovery rules remain:
unmarked types would otherwise evade marker-only selection. Current counts come from generated `rules.json`,
including status and the separate retirement registry, rather than a hard-coded expected total.
