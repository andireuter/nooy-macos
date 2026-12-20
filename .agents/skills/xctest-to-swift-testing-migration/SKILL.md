---
name: xctest-to-swift-testing-migration
description: Use this skill when migrating Swift tests from XCTest to Apple's Swift Testing framework. Apply it when the user asks to convert XCTestCase tests, XCTest assertions, XCTest expectations, setUp/tearDown, async XCTest tests, parameterized XCTest patterns, or legacy XCTest files into Swift Testing using import Testing, @Test, @Suite, #expect, #require, traits, tags, and async/await.
---

# XCTest to Swift Testing Migration

## Goal

Migrate XCTest code to Swift Testing incrementally and safely.

Swift Testing can coexist with XCTest, so do not require a full test-suite rewrite unless the user asks for it. Convert focused files or test groups first, preserve behavior, and keep legacy XCTest where it is still needed.

## Migration Strategy

Use this order:

1. Identify the XCTest file, class, and methods to migrate.
2. Preserve the tested behavior and names.
3. Replace `import XCTest` with `import Testing` unless XCTest-only APIs remain.
4. Convert `XCTestCase` classes to `@Suite` structs when grouping is useful.
5. Convert `func test...()` methods to `@Test` functions.
6. Convert assertions to `#expect`.
7. Convert `XCTUnwrap` or force unwraps to `#require`.
8. Convert repeated near-duplicate tests to parameterized `@Test(arguments:)` when appropriate.
9. Replace XCTest expectations with async/await if possible.
10. Leave UI tests, performance tests, and XCTest-only snapshot tests in XCTest unless the user explicitly asks for alternatives.

## Basic Conversion

Before:

```swift
import XCTest
@testable import MyApp

final class UserFormatterTests: XCTestCase {
    func testFormatsDisplayName() {
        let user = User(firstName: "Ada", lastName: "Lovelace")

        XCTAssertEqual(user.displayName, "Ada Lovelace")
    }
}
```

After:

```swift
import Testing
@testable import MyApp

@Suite("User formatter")
struct UserFormatterTests {
    @Test
    func formatsDisplayName() {
        let user = User(firstName: "Ada", lastName: "Lovelace")

        #expect(user.displayName == "Ada Lovelace")
    }
}
```

## Assertion Mapping

| XCTest | Swift Testing |
|---|---|
| `XCTAssertEqual(a, b)` | `#expect(a == b)` |
| `XCTAssertNotEqual(a, b)` | `#expect(a != b)` |
| `XCTAssertTrue(value)` | `#expect(value)` |
| `XCTAssertFalse(value)` | `#expect(!value)` |
| `XCTAssertNil(value)` | `#expect(value == nil)` |
| `XCTAssertNotNil(value)` | `#expect(value != nil)` |
| `XCTFail("message")` | `Issue.record("message")` |
| `XCTUnwrap(value)` | `try #require(value)` |
| `XCTAssertThrowsError` | `#expect(throws:)` when appropriate |
| `XCTAssertNoThrow` | call with `try` and let the test fail if it throws |

Prefer idiomatic Swift expressions over mechanical one-to-one rewrites.

## Optional Migration

Before:

```swift
func testLoadsCurrentUser() throws {
    let user = try XCTUnwrap(store.currentUser)

    XCTAssertEqual(user.id, expectedID)
}
```

After:

```swift
@Test
func loadsCurrentUser() throws {
    let user = try #require(store.currentUser)

    #expect(user.id == expectedID)
}
```

## Async Migration

Before:

```swift
func testFetchesProfile() async throws {
    let profile = try await service.fetchProfile(id: "123")

    XCTAssertEqual(profile.name, "Ada")
}
```

After:

```swift
@Test
func fetchesProfile() async throws {
    let profile = try await service.fetchProfile(id: "123")

    #expect(profile.name == "Ada")
}
```

## Expectation Migration

For callback-based code, first prefer converting the production or test helper API to async/await using continuations.

Before:

```swift
func testCompletesCallback() {
    let expectation = expectation(description: "Callback completes")

    service.fetchProfile(id: "123") { result in
        XCTAssertTrue(result.isSuccess)
        expectation.fulfill()
    }

    wait(for: [expectation], timeout: 1.0)
}
```

After:

```swift
@Test
func completesCallback() async throws {
    let result = await withCheckedContinuation { continuation in
        service.fetchProfile(id: "123") { result in
            continuation.resume(returning: result)
        }
    }

    #expect(result.isSuccess)
}
```

If the callback API is complex or cancellation-sensitive, preserve XCTest until the async migration can be done safely.

## setUp and tearDown Migration

Prefer local setup inside each test when short.

Before:

```swift
final class SettingsStoreTests: XCTestCase {
    private var store: SettingsStore!

    override func setUp() {
        store = SettingsStore(storage: .inMemory)
    }

    override func tearDown() {
        store = nil
    }

    func testPersistsSelectedTheme() {
        store.selectedTheme = .dark

        XCTAssertEqual(store.selectedTheme, .dark)
    }
}
```

After:

```swift
@Suite("Settings store")
struct SettingsStoreTests {
    @Test
    func persistsSelectedTheme() {
        let store = SettingsStore(storage: .inMemory)

        store.selectedTheme = .dark

        #expect(store.selectedTheme == .dark)
    }
}
```

If setup is expensive or shared, use suite-level stored properties only when the test design remains isolated and safe for parallel execution.

## Parameterized Test Migration

Before:

```swift
func testFormatsUSDZero() {
    XCTAssertEqual(formatter.string(from: 0), "$0.00")
}

func testFormatsUSDTwelveFifty() {
    XCTAssertEqual(formatter.string(from: 12.5), "$12.50")
}
```

After:

```swift
@Test("Formats USD currency", arguments: [
    (amount: Decimal(0), expected: "$0.00"),
    (amount: Decimal(12.5), expected: "$12.50"),
])
func formatsUSDCurrency(amount: Decimal, expected: String) {
    #expect(formatter.string(from: amount) == expected)
}
```

Use parameterized tests when cases differ only by input and expected output.

## Keep as XCTest

Do not migrate these automatically unless the user asks and a safe alternative exists:

- `XCTestCase` UI tests using `XCUIApplication`
- performance tests using `measure`
- snapshot tests that depend on XCTest-based libraries
- tests with extensive XCTest observation/custom runner behavior
- tests targeting older toolchains that cannot use Swift Testing
- tests with callback expectations that are risky to rewrite quickly

Swift Testing and XCTest can run side by side, so incremental migration is acceptable.

## Naming Migration

Remove the `test` prefix from function names when converting to Swift Testing.

Before:

```swift
func testSubmitIsDisabledWhenEmailIsInvalid()
```

After:

```swift
@Test
func submitIsDisabledWhenEmailIsInvalid()
```

Use display names when useful:

```swift
@Test("Submit is disabled when email is invalid")
func submitIsDisabledWhenEmailIsInvalid() { }
```

## Traits and Tags During Migration

Use traits and tags to preserve metadata or improve organization.

```swift
extension Tag {
    @Tag static var persistence: Self
}

@Test(.tags(.persistence))
func persistsSession() {
    #expect(store.session != nil)
}
```

Use `.enabled(if:)` for explicit conditional tests, not as a way to hide broken tests.

## Migration Review Checklist

1. Confirm behavior is preserved.
2. Confirm `import XCTest` is removed unless still needed.
3. Confirm `XCTestCase` subclassing is removed for migrated tests.
4. Confirm each migrated test has `@Test`.
5. Confirm `XCTAssert...` calls are converted to `#expect`.
6. Confirm `XCTUnwrap` and force unwraps are converted to `#require`.
7. Confirm async tests use `async throws` directly.
8. Confirm repeated examples are parameterized where useful.
9. Confirm migrated tests are safe for parallel execution.
10. Confirm XCTest-only tests remain in XCTest with a clear reason.


## Accuracy Template

When producing structured output, use `template.md` in this skill directory as the response pattern. Adapt the template to the user's specific task and omit irrelevant sections.
