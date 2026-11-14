# E2E Testing for Domain-Centric Architecture

Practical guide for browser-based end-to-end testing using Playwright with data-test attributes and the Page Object Pattern.

---

## Table of Contents

- [Introduction](#introduction)
- [Data-Test Attributes](#data-test-attributes)
- [Page Object Pattern](#page-object-pattern)
- [Test Organization](#test-organization)
- [Writing E2E Tests](#writing-e2e-tests)
- [Every criterion a test, the happy path end to end](#every-criterion-a-test-the-happy-path-end-to-end)
- [Preconditions through the input ports](#preconditions-through-the-input-ports)
- [Best Practices](#best-practices)
- [Anti-Patterns](#anti-patterns)
- [CI/CD Integration](#cicd-integration)
- [Related Documentation](#related-documentation)

---

## Introduction

E2E tests verify the complete user journey through your application. In domain-centric architecture, E2E tests sit at the top of the testing pyramid—few in number but critical for validating full-stack behavior.

Which scenario of a story gets an E2E test — its happy path, and a scenario only a browser can observe — is set out in [Test Levels](testing-levels.md); this guide covers how the browser test itself is written.

**When to use E2E tests:**
- Critical user flows (checkout, authentication)
- Cross-bounded context interactions
- Smoke tests for deployments

**When NOT to use E2E tests:**
- Testing domain logic (use unit tests)
- Testing use case orchestration (use application tests)
- Testing every edge case (slow and brittle)

---

## Data-Test Attributes

### The Problem

Brittle selectors couple tests to UI implementation details:

```java
// ❌ BAD: Breaks on text/CSS changes
page.locator("button:has-text('Add to Cart')").click();
page.locator(".product-card").first().click();
page.locator("a:has-text('View Details')").click();
```

### The Solution

Use `data-test` attributes to create a stable test contract:

```html
<!-- Template -->
<button data-test="product-add-to-cart-button">Add to Cart</button>
<a href="/products/1" data-test="product-view-details-link">View Details</a>
```

```java
// ✅ GOOD: Stable selectors
page.locator("[data-test='product-add-to-cart-button']").click();
page.locator("[data-test='product-view-details-link']").first().click();
```

### Naming Convention

Pattern: `{context}-{element}-{action}` (kebab-case)

| Element Type | Pattern | Example |
|--------------|---------|---------|
| Buttons | `{context}-{action}-button` | `product-add-to-cart-button` |
| Links | `{context}-{target}-link` | `cart-checkout-link` |
| Inputs | `{context}-{field}-input` | `buyer-email-input` |
| Containers | `{context}-{name}-container` | `product-card-container` |
| Forms | `{context}-{name}-form` | `buyer-info-form` |

### Examples by Feature

**Product Catalog:**
- `product-card-container`
- `product-view-details-link`
- `product-add-to-cart-button`
- `product-detail-container`

**Shopping Cart:**
- `cart-item-container`
- `cart-checkout-link`
- `cart-remove-item-button`

**Checkout:**
- `buyer-email-input`
- `buyer-continue-button`
- `checkout-place-order-button`
- `confirmation-message`

### A marker, not a position

**Rule: a locator names a stable marker of the element itself, never its position among siblings.**

A `data-test` attribute is stable only as long as the locator relies on nothing else. A position does:

```java
// ❌ BAD: the second title within one parent — breaks when each task gets an entry of its own
page.locator("//*[@data-test='task-title'][2]");

// ✅ GOOD: the task this test created, found by its marker and the value the test gave it
page.locator("[data-test='task']").filter(new Locator.FilterOptions().setHasText(title));
```

The first locator finds nothing as soon as a later change wraps each task in an element of its own, although
the page is right. The test then changes without a change in behaviour — the property Kent Beck's *Test
Desiderata* call *structure-insensitive* is lost. Where several elements carry the same marker, the test tells
them apart by the data it created itself ([Test Levels](testing-levels.md#a-fresh-fixture-at-every-level)),
or the markup gives each one a marker of its own (`data-task-id`). Filtering by the test's own unique value
is not a selector by visible text: the value is the test's fixture, not the page's copy.

### Template Integration

```html
<!-- Before -->
<div class="product-card">
  <a href="/products/1">View Details</a>
  <button>Add to Cart</button>
</div>

<!-- After -->
<div class="product-card" data-test="product-card-container">
  <a href="/products/1" data-test="product-view-details-link">View Details</a>
  <button data-test="product-add-to-cart-button">Add to Cart</button>
</div>
```

---

## Page Object Pattern

### Why Page Objects?

Page Objects encapsulate page-specific selectors and interactions, providing:

- **Single point of change** - Selectors defined once per page
- **Readable tests** - Tests read like business workflows
- **Type-safe navigation** - Compiler catches invalid transitions
- **Reusability** - Page objects shared across test classes

### Design Rules

1. **One page object per page/view** - Each distinct page gets its own class
2. **Fluent API** - Navigation methods return the target page object
3. **URL validation** - Constructors validate expected URL pattern (fail-fast)
4. **Centralized selectors** - All `data-test` values are private constants
5. **No assertions in page objects** - Page objects return data; tests assert

### Structure

```text
src/test-e2e/java/com/company/project/e2e/pages/
├── BasePage.java              # Common methods for all pages
├── ProductCatalogPage.java    # Product listing interactions
├── ProductDetailPage.java     # Product detail and add to cart
├── CartPage.java              # Shopping cart operations
├── BuyerInfoPage.java         # Checkout: buyer information
├── DeliveryPage.java          # Checkout: delivery address
├── PaymentPage.java           # Checkout: payment selection
├── ReviewPage.java            # Checkout: order review
└── ConfirmationPage.java      # Order confirmation
```

### BasePage Implementation

```java
public abstract class BasePage {
    protected static final String BASE_URL = System.getProperty("e2e.baseUrl", "http://localhost:8080");
    protected final Page page;

    protected BasePage(Page page, String expectedUrlPattern) {
        this.page = page;
        page.waitForURL(BASE_URL + expectedUrlPattern);
    }

    protected BasePage(Page page) {
        this.page = page;
    }

    protected void click(String dataTest) {
        page.locator("[data-test='" + dataTest + "']").click();
    }

    protected void clickFirst(String dataTest) {
        page.locator("[data-test='" + dataTest + "']").first().click();
    }

    protected void fill(String name, String value) {
        page.locator("input[name='" + name + "']").fill(value);
    }

    protected void waitFor(String dataTest) {
        page.locator("[data-test='" + dataTest + "']").first().waitFor();
    }

    protected boolean exists(String dataTest) {
        return page.locator("[data-test='" + dataTest + "']").count() > 0;
    }

    protected boolean pageContains(String text) {
        return page.locator("body").textContent().contains(text);
    }
}
```

### Example Page Object

```java
public class BuyerInfoPage extends BasePage {
    private static final String URL_PATTERN = "/checkout/buyer";
    private static final String CONTINUE_BUTTON = "buyer-continue-button";
    private static final String LOGIN_LINK = "buyer-login-link";

    public BuyerInfoPage(Page page) {
        super(page, URL_PATTERN);
    }

    public BuyerInfoPage fillBuyerInfo(String email, String firstName,
                                        String lastName, String phone) {
        fill("email", email);
        fill("firstName", firstName);
        fill("lastName", lastName);
        fill("phone", phone);
        return this;
    }

    public DeliveryPage continueToDelivery() {
        click(CONTINUE_BUTTON);
        return new DeliveryPage(page);
    }

    public LoginPage goToLogin() {
        click(LOGIN_LINK);
        return new LoginPage(page);
    }

    public boolean hasValidationErrors() {
        return pageContains("valid email") || pageContains("error");
    }
}
```

### Example: ProductCatalogPage

```java
public class ProductCatalogPage extends BasePage {
    private static final String URL_PATTERN = "/products";
    private static final String PRODUCT_CARD = "product-card";
    private static final String VIEW_DETAILS_LINK = "product-view-details-link";

    public ProductCatalogPage(Page page) {
        super(page, URL_PATTERN);
        waitFor(PRODUCT_CARD);
    }

    public static ProductCatalogPage navigateTo(Page page) {
        page.navigate(BASE_URL + URL_PATTERN);
        return new ProductCatalogPage(page);
    }

    public ProductDetailPage viewFirstProduct() {
        clickFirst(VIEW_DETAILS_LINK);
        return new ProductDetailPage(page);
    }

    public boolean hasProducts() {
        return exists(PRODUCT_CARD);
    }
}
```

---

## Test Organization

### Directory Structure

```text
src/test-e2e/java/com/company/project/e2e/
├── BaseE2ETest.java           # Common test setup
├── CheckoutGuestE2ETest.java  # Guest checkout flow tests
├── CheckoutLoginE2ETest.java  # Authenticated checkout tests
└── pages/                     # Page objects
    ├── BasePage.java
    ├── ProductCatalogPage.java
    └── ...
```

### BaseE2ETest Setup

```java
public abstract class BaseE2ETest {
    protected static final String BASE_URL = System.getProperty("e2e.baseUrl", "http://localhost:8080");
    protected static final boolean HEADLESS = Boolean.parseBoolean(System.getProperty("e2e.headless", "true"));

    protected static Playwright playwright;
    protected static Browser browser;
    protected BrowserContext context;
    protected Page page;

    @BeforeAll
    static void launchBrowser() {
        playwright = Playwright.create();
        browser = playwright.chromium().launch(
            new BrowserType.LaunchOptions().setHeadless(HEADLESS)
        );
    }

    @AfterAll
    static void closeBrowser() {
        if (browser != null) browser.close();
        if (playwright != null) playwright.close();
    }

    @BeforeEach
    void createContextAndPage() {
        context = browser.newContext();
        page = context.newPage();
    }

    @AfterEach
    void closeContext() {
        if (context != null) context.close();
    }

    protected void navigateTo(String path) {
        page.navigate(BASE_URL + path);
    }

    protected void waitForUrl(String urlPattern) {
        page.waitForURL(BASE_URL + urlPattern);
    }

    protected String getCurrentPath() {
        return page.url().replace(BASE_URL, "");
    }
}
```

---

## Writing E2E Tests

### A happy-path test

A story's end-to-end test proves its happy path, and nothing before it: the preconditions come in through the
input ports ([Preconditions through the input ports](#preconditions-through-the-input-ports)), the test performs
the one interaction the story is about and asserts what the user sees.

```java
@DisplayName("Guest checkout")
class PlaceOrderAsGuestE2ETest extends BaseE2ETest {

    @Test
    @DisplayName("A guest places an order for the items in the cart")
    void placesAnOrderAsGuest() {
        CartId cart = cartWith(unique("Desk lamp"));          // precondition, through the input port

        ReviewPage review = ReviewPage.navigateTo(page, cart);
        ConfirmationPage confirmation = review.placeOrder();  // the one interaction under test

        assertTrue(confirmation.isOrderConfirmed());
    }
}
```

`cartWith` calls the use cases the pages call — add an item, enter buyer, delivery and payment — so the review page
opens on a state the application itself produced. Each of those steps has an end-to-end test of its own, the
happy path of the story that delivered it.

### A journey test

Only a journey test walks the whole way, page by page, to the outcome of an epic
([Test Levels](testing-levels.md#smoke-test-happy-path-test-journey-test)). It is a regression guard over
delivered stories, not a story's criterion, and it is green when it is written.

```java
@DisplayName("Guest Checkout E2E Tests")
class CheckoutGuestE2ETest extends BaseE2ETest {

    @Test
    @DisplayName("Complete checkout flow as guest user")
    void completeGuestCheckoutFlow() {
        // the journey: every step through the page, from the catalog to the confirmation

        // Step 1: Browse catalog and add product
        ProductCatalogPage catalog = ProductCatalogPage.navigateTo(page);
        ProductDetailPage detail = catalog.viewFirstProduct();
        detail.addToCart();

        // Step 2: Verify cart and start checkout
        CartPage cart = CartPage.navigateTo(page);
        assertTrue(cart.hasItems(), "Cart should have at least one item");

        // Step 3: Fill buyer information
        BuyerInfoPage buyer = cart.proceedToCheckout();
        DeliveryPage delivery = buyer
            .fillBuyerInfo("guest@example.com", "Test", "Guest", "+1-555-0100")
            .continueToDelivery();

        // Step 4: Fill delivery information
        PaymentPage payment = delivery
            .fillAddress("123 Main Street", "Springfield", "12345", "US", "IL")
            .selectFirstShippingOption()
            .continueToPayment();

        // Step 5: Select payment
        ReviewPage review = payment
            .selectFirstPaymentProvider()
            .continueToReview();

        // Step 6: Verify and place order
        assertTrue(review.showsEmail("guest@example.com"));
        ConfirmationPage confirmation = review.placeOrder();

        // Step 7: Verify confirmation
        assertTrue(confirmation.isOrderConfirmed());
    }
}
```

### Test Characteristics

- **Readable** - Tests read like user stories
- **Isolated** - Each test starts with fresh browser context
- **Focused** - One flow per test
- **Verifiable** - Clear assertions at key points

---

## Every criterion a test, the happy path end to end

**Rule: every acceptance criterion of a story has a test. One scenario per story — its happy path — gets the
end-to-end test; every other criterion is tested integrated, at the level of
[Test Levels](testing-levels.md#the-happy-path-end-to-end-the-rest-integrated).**

The exception is a criterion whose `Then` only a browser can observe — a countdown, a script's reaction to a
click, a notification. It gets an end-to-end test too, and the plan says why (`browser-only: <why>`). A browser
test per criterion tests the same wiring again, runs slower and fails for reasons that have nothing to do with
the criterion.

A test is easiest to keep honest when the mapping is explicit: each criterion's test is recorded next to the
criterion's key rather than guessed from test names.

```markdown
| criterion | test |
| --- | --- |
| shows-empty-state | com.example.reporting.MonthlyReportPageTest#showsEmptyState |
| lists-newest-first | com.example.reporting.MonthlyReportPageTest#listsNewestFirst |
```

Three rules keep that mapping meaningful, at every level.

**The criterion's key never appears in the test.** Not in its name, not in a display name, not in a
comment. A test says what the user can observe (`showsEmptyState`), and the link between criterion
and test lives in the table alone. A key written into a test name pins the test to a story that will
be closed long before the test is deleted.

**Red for the right reason, before the code exists.** A new test must fail on its
*assertion*, not on a missing class or a wiring error, and it must not be green before the behaviour
is built. A test that is green too early proves nothing about the criterion — and the most common
cause is a stub that returns the very answer the criterion expects, so a stub should throw instead of
answering.

**No later step edits it.** The code changes until the test passes; the test does not change until
the criterion does. A test rewritten to match the implementation has stopped being evidence.

### When there is no browser to drive

A story's happy path still needs an end-user test when the story has no user interface — and the right shape
is then the highest level the project can actually run today, not a browser runner installed for the
occasion:

| The story delivers | The end-user test drives |
|---|---|
| a server-rendered page or a client app | the browser, through Page Objects (the rest of this document) |
| an HTTP API | the running application over HTTP, asserting status and payload |
| a message consumer | the message, published as a producer would, asserting the effect |
| a scheduled job | the job's entry point, with the clock or trigger the project uses |
| a use case with no surface yet | the input port in the wired application, with the note that no surface exists |

The last row is a real answer, not a fallback to be embarrassed about: a criterion whose actor has
no way in yet is a scoping question, and inventing a page or an endpoint to make a test possible
delivers a surface nobody specified — including, where it needs a guard, an authorisation decision
nobody reviewed. Test at the highest level that exists, say so, and let the missing surface be
decided as its own piece of work.

Adding a test framework the project does not have is a stack decision, never part of delivering a
story. That is exactly why a project that shows pages takes it **before its first story**. Otherwise
every story about a page falls back to reading the page's markup or script as text. Such a test proves
the wording, not what the browser does: that a countdown ticks, that a click hides a hint, that a
notification appears. A fallback taken story by story is a decision nobody took, and it grows with
every story. So the project sets up its browser runner once, when it is created, or records that it
deliberately has none.

### Adding a browser runner to an existing project

A project that shows pages and has no browser runner gets one as its own step, before the next story
that needs it — never inside that story:

1. **Pick the runner the stack already speaks.** The one the project's build can run without a second
   toolchain: a library in the test dependencies for a JVM or .NET build, a package in the project's
   own package manager for a JavaScript build. Pin its version, and install the browser builds that
   release expects.
2. **Give the browser tests their own place and command.** A source set or test project of their own,
   and one command that runs them; they are slower than the unit tests and may need the application
   running, so they are not mixed into the fast suite. Decide where the application runs — started by
   the test or beside it (below) — and say which.
3. **Write one smoke test first.** It opens the start page and asserts its title through a stable
   `data-test` selector — nothing about behaviour yet. The Page Object and the base class it needs
   are the ones every later test uses.
4. **Show that it can fail.** Empty the start page's title, run the command, see the smoke test go
   red, put the title back, see it green. A browser test that has never been red may be testing
   nothing — a wrong URL, a page that never loaded, a selector that matches an error page.
5. **Record it where the next change is planned.** The command and the runner's name go where the
   project keeps its build facts, so a plan takes browser tests as the shape for a page instead of
   falling back to reading markup as text.

### Time and permissions belong to the test

A page that counts, polls or expires is tested with a **fake clock** that moves only when the test moves
it, never with a sleep. Install it before the page loads, at a fixed time, and pause it there — installed
alone, the fake clock still runs at real speed, and a countdown test depends on how fast the machine is.
Then move it: five minutes of waiting become one call, and the countdown ticks in the order it would in
real time.

```java
page.clock().install(new Clock.InstallOptions().setTime("2026-01-05T08:00:00Z"));
page.clock().pauseAt("2026-01-05T08:00:00Z");
page.navigate(baseUrl + "/");
page.locator("[data-test='start-button']").click();
page.clock().runFor(3_000);
assertThat(page.locator("[data-test='remaining']")).hasText("04:57");
```

A browser API whose answer belongs to the user — notifications, geolocation, the clipboard — is
replaced before the page loads by a **stand-in** that records what it is asked and answers as the test
decides. "The user allowed it" and "the user refused it" are then two tests, not a manual click, and a
notification a headless browser would never show becomes observable.

### Where the application runs

Two variants, and a project picks one and says which:

- **Started by the test**, on a free port (`@SpringBootTest(webEnvironment = RANDOM_PORT)`, a
  `WebApplicationFactory` hosting Kestrel). The suite needs nothing running first and runs the same on a
  laptop, in CI and in an agent's shell. The default for a project whose pages need only the application.
- **Started beside the test**, its address passed in (`e2e.baseUrl`, `E2E_BASE_URL`), as the base classes
  above and the pipeline below do. For a system that needs a database or other services up first, and for
  running the same suite against a staging environment.

Mixing them by accident — a suite that starts the application and still reads a base URL — tests a
different instance than the one it started.

---

## Preconditions through the input ports

An end-to-end test is about one interaction: the click, the form, the page under test. Everything before it is
precondition, and how it gets there decides whether the test is fast, stable and honest.

### Fresh fixture, end to end

**Rule: an end-to-end test builds its own preconditions, with data of its own, and reads nothing another test
can change.**

The rule of [Test Levels](testing-levels.md#a-fresh-fixture-at-every-level) holds here with more force: the
suite shares one running application and often one store, so a test that reads what another one wrote fails in
one order and passes in the other. Each test creates its own records — a title with a random part, a user of its
own — and asserts only about them. A seeded record is shared: a test that changes it, or needs one of its values
to be exact, creates its own instead.

### Through the input ports, never through SQL

**Rule: an end-to-end test puts its preconditions in place through the application's input ports, never by
writing to the database.**

The test is one more incoming adapter. It calls the same use cases the page calls, so every invariant of the
domain holds for the data it creates, and a change to the schema does not break it. Rows written with SQL pass
both by: the test builds a state the application could never reach, and it breaks on a renamed column the
application handles fine. Clicking the preconditions through the pages is the other mistake: the test gets slow
and fails on pages it is not about.

```java
@Test
@DisplayName("Completes an open task")
void completesAnOpenTask() {
    String title = unique("Write report");
    addTask.execute(new AddTaskCommand(owner, title));    // precondition, through the input port

    TaskListPage list = TaskListPage.navigateTo(page);
    list.complete(title);                                 // the one interaction under test

    assertThat(list.task(title)).hasAttribute("data-state", "done");
}
```

Where the test starts the application in its own process, it takes the input port from the wired application.
Where the application runs beside the test, the entry that seeds it — an endpoint, a command — lives in the test
source set or in a test profile, never in production code. A seeding endpoint that ships is a way past every
check the page makes.

A session is a precondition too. The test obtains it from an API or a token and hands it to the browser context;
only the test of the login itself fills the login form.

### Skipping the clicks loses no coverage

**Rule: every step an end-to-end test puts in place directly has a test of its own that proves it through the
surface.**

The test above adds its task through the input port because adding a task has an end-to-end test of its own —
the happy path of the story that delivered it. Only an epic's journey test walks the whole way, page by page,
to the epic's outcome ([Test Levels](testing-levels.md#smoke-test-happy-path-test-journey-test)). A
precondition that no test proves through the surface is a gap: write that test first, or click the step through
here and say why.

---

## Best Practices

### 1. Keep Tests Focused
One user flow per test. If a test does multiple things, split it.

### 2. Use Descriptive Names
```java
@DisplayName("Guest checkout completes with confirmation number")
void completeGuestCheckoutFlow() { }
```

### 3. Fail Fast with URL Validation
Page objects validate URLs in constructors to catch navigation errors immediately.

### 4. Prefer Explicit Waits
```java
// ✅ GOOD: Wait for specific element
waitFor("product-card-container");

// ❌ BAD: Arbitrary sleep
Thread.sleep(1000);
```

### 5. Test Only Critical Paths
E2E tests are expensive. Reserve them for:
- Happy path user journeys
- Critical business flows
- Cross-context integration

### 6. Run Headless in CI
```bash
./gradlew test-e2e -De2e.headless=true
```

---

## Anti-Patterns

### ❌ Brittle Selectors
```java
// ❌ BAD: Coupled to text and CSS
page.locator("button:has-text('Add to Cart')").click();
page.locator(".btn-primary").click();
```

### ❌ Assertions in Page Objects
```java
// ❌ BAD: Page object making assertions
public class CartPage extends BasePage {
    public void verifyItemCount(int expected) {
        assertEquals(expected, getItemCount()); // Don't!
    }
}

// ✅ GOOD: Return data, let tests assert
public class CartPage extends BasePage {
    public int getItemCount() {
        return page.locator("[data-test='cart-item']").count();
    }
}
```

### ❌ Hardcoded Waits
```java
// ❌ BAD: Arbitrary delay
Thread.sleep(2000);

// ✅ GOOD: Wait for condition
page.waitForURL(BASE_URL + "/checkout/buyer");
waitFor("buyer-info-form");
```

### ❌ Testing Everything with E2E
```java
// ❌ BAD: Testing validation logic with E2E
@Test
void shouldRejectInvalidEmailFormat() { ... }

// ✅ GOOD: Test validation in unit tests, E2E for happy paths
```

### ❌ Duplicate Selectors
```java
// ❌ BAD: Selectors scattered across tests
page.locator("[data-test='product-add-to-cart-button']").click();
// ... later in another test
page.locator("[data-test='product-add-to-cart-button']").click();

// ✅ GOOD: Centralized in page object
public class ProductDetailPage extends BasePage {
    private static final String ADD_TO_CART_BUTTON = "product-add-to-cart-button";

    public void addToCart() {
        click(ADD_TO_CART_BUTTON);
    }
}
```

---

## CI/CD Integration

### Gradle Configuration

```groovy
// build.gradle
sourceSets {
    'test-e2e' {
        java.srcDirs = ['src/test-e2e/java']
        resources.srcDirs = ['src/test-e2e/resources']
        compileClasspath += sourceSets.main.output
        runtimeClasspath += sourceSets.main.output
    }
}

task 'test-e2e'(type: Test) {
    testClassesDirs = sourceSets.'test-e2e'.output.classesDirs
    classpath = sourceSets.'test-e2e'.runtimeClasspath

    systemProperty 'e2e.baseUrl', System.getProperty('e2e.baseUrl', 'http://localhost:8080')
    systemProperty 'e2e.headless', System.getProperty('e2e.headless', 'true')
}
```

### Running Tests

```bash
# Run with defaults (headless, localhost:8080)
./gradlew test-e2e

# Run against staging environment
./gradlew test-e2e -De2e.baseUrl=https://staging.example.com

# Run with visible browser (debugging)
./gradlew test-e2e -De2e.headless=false
```

### CI Pipeline Example

```yaml
e2e-tests:
  stage: test
  services:
    - name: application:latest
      alias: app
  script:
    - ./gradlew test-e2e -De2e.baseUrl=http://app:8080 -De2e.headless=true
  artifacts:
    when: always
    paths:
      - build/reports/test-e2e/
```

---

## Related Documentation

- [Test Levels](testing-levels.md) - Which scenario is tested at which level, and how a test at any level holds
- [ArchUnit Governance](./archunit-governance.md) - Architecture testing
