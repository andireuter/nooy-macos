---
name: swift-testing
description: Use this skill when writing, reviewing, or refactoring tests with Apple's Swift Testing framework. Apply it for SwiftUI app tests, Swift package tests, async/await tests, parameterized tests, test tags, traits, suites, expectations, required values, and modern Swift test organization using import Testing, @Test, @Suite, #expect, and #require.
---

# Swift Testing

## Goal

Write modern Swift tests with the Swift Testing framework.

Use Swift Testing for new Swift test code when the project supports it. Prefer expressive tests based on macros, Swift expressions, async/await, parameterized tests, tags, and traits.

## Imports

Use:

```swift
import Testing
@testable import AppModule
```

Do not import XCTest in a file that is meant to use Swift Testing unless the test intentionally bridges existing XCTest-only utilities.

## Basic Test Pattern

Prefer free functions or grouped tests in suites.

```swift
import Testing
@testable import MyApp

@Test
func formatsDisplayName() {
    let user = User(firstName: "Ada", lastName: "Lovelace")

    #expect(user.displayName == "Ada Lovelace")
}
```

Use a descriptive display name when it improves reports:

```swift
@Test("Formats full display name")
func formatsDisplayName() {
    let user = User(firstName: "Ada", lastName: "Lovelace")

    #expect(user.displayName == "Ada Lovelace")
}
```

## Suites

Use `@Suite` to group related tests.

```swift
@Suite("User display formatting")
struct UserDisplayFormattingTests {
    @Test
    func formatsFullName() {
        let user = User(firstName: "Ada", lastName: "Lovelace")

        #expect(user.displayName == "Ada Lovelace")
    }
}
```

Prefer suites for feature areas, domain types, view models, services, and reducers.

Good suite names:

```text
AuthenticationViewModelTests
SettingsStoreTests
ProfileFormattingTests
SearchServiceTests
```

## Expectations

Use `#expect` for assertions.

Prefer:

```swift
#expect(result == .success)
#expect(items.count == 3)
#expect(user.isPremium)
#expect(errorMessage == nil)
```

Avoid translating tests into XCTest-style assertions:

```swift
XCTAssertEqual(items.count, 3)
XCTAssertTrue(user.isPremium)
```

Swift Testing expectations should read like normal Swift expressions.

## Required Values

Use `#require` when the test cannot continue without a value.

```swift
@Test
func loadsCurrentUser() async throws {
    let user = try #require(await store.currentUser())

    #expect(user.id == expectedID)
}
```

Use `#require` for optionals, lookup results, decoded fixtures, and async resources that must exist before assertions make sense.

Avoid force unwraps:

```swift
let user = users.first!
```

Prefer:

```swift
let user = try #require(users.first)
```

## Async Tests

Use `async` and `throws` directly.

```swift
@Test
func fetchesProfile() async throws {
    let service = ProfileService(client: .mockSuccess)

    let profile = try await service.fetchProfile(id: "123")

    #expect(profile.name == "Ada")
}
```

Avoid XCTest expectations for new Swift Testing tests unless testing callback-only APIs that cannot be wrapped.

Prefer wrapping callback APIs with continuations when appropriate.

## Parameterized Tests

Use parameterized tests when the same behavior must be validated across multiple values.

```swift
@Test("Formats currency", arguments: [
    (amount: 0, expected: "$0.00"),
    (amount: 12.5, expected: "$12.50"),
    (amount: 100, expected: "$100.00"),
])
func formatsCurrency(amount: Decimal, expected: String) {
    let formatter = CurrencyFormatter(locale: Locale(identifier: "en_US"))

    #expect(formatter.string(from: amount) == expected)
}
```

Use parameterization instead of copy-pasting near-identical tests.

## Traits

Use traits to describe behavior, grouping, conditions, and execution metadata.

Common uses:

```swift
@Test(.enabled(if: FeatureFlags.newCheckout))
func calculatesNewCheckoutTotal() {
    #expect(calculator.total == expectedTotal)
}
```

Use traits for:

- conditional execution
- feature flags
- OS or platform constraints
- time limits
- tags
- known limitations
- CI filtering

Do not hide broken tests with conditional disabling unless the condition is explicit and documented.

## Tags

Use tags for cross-cutting categories.

```swift
extension Tag {
    @Tag static var networking: Self
    @Tag static var persistence: Self
    @Tag static var uiModel: Self
}

@Test(.tags(.persistence))
func storesSession() throws {
    #expect(store.session != nil)
}
```

Use tags to help run focused subsets in CI or during local development.

## Parallel Execution

Swift Testing tests run well with Swift Concurrency and can run in parallel by default.

Write tests so they are isolated:

- Avoid shared mutable global state.
- Avoid dependence on test execution order.
- Use unique temporary directories, identifiers, and stores.
- Reset dependency containers per test.
- Avoid singletons unless they can be safely overridden and restored.

Bad:

```swift
GlobalSettings.currentUserID = "123"
```

Better:

```swift
let settings = SettingsStore(userID: "123")
```

## SwiftUI Testing Scope

For SwiftUI apps, use Swift Testing primarily for:

- view models
- reducers
- stores
- formatters
- services
- design-system logic
- navigation state
- validation logic
- accessibility label builders

Do not try to snapshot-test visual SwiftUI rendering with Swift Testing alone unless the project has a dedicated snapshot library.

## Naming Rules

Use behavior-oriented names.

Good:

```swift
@Test func disablesSubmitWhenEmailIsInvalid()
@Test func showsUpgradePromptForFreeUsers()
@Test func persistsSelectedTheme()
```

Avoid vague names:

```swift
@Test func testButton()
@Test func test1()
@Test func success()
```

## Fixtures

Prefer small inline fixtures for simple values.

Create fixture helpers when setup repeats:

```swift
enum UserFixture {
    static func premiumUser() -> User {
        User(id: "premium", plan: .premium)
    }
}
```

Keep fixtures deterministic.

## Error Testing

Use `throws` and expectation expressions.

```swift
@Test
func rejectsInvalidEmail() throws {
    #expect(throws: ValidationError.invalidEmail) {
        try EmailAddress("invalid")
    }
}
```

When matching exact error behavior is not required, assert the resulting state instead of over-specifying implementation details.

## Review Checklist

When reviewing Swift Testing code:

1. Confirm the file imports `Testing`.
2. Confirm tests use `@Test` and suites use `@Suite` where useful.
3. Confirm assertions use `#expect`.
4. Confirm required setup values use `#require` instead of force unwraps.
5. Confirm async tests use `async throws` directly.
6. Confirm parameterized tests are used for repeated examples.
7. Confirm tags and traits are meaningful, not decorative.
8. Confirm tests are isolated and safe for parallel execution.
9. Confirm names describe behavior.
10. Confirm tests avoid XCTest unless intentionally testing legacy code.


## Accuracy Template

When producing structured output, use `template.md` in this skill directory as the response pattern. Adapt the template to the user's specific task and omit irrelevant sections.
