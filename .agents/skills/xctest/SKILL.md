---
name: xctest
description: Use this skill when writing, reviewing, maintaining, or refactoring Swift tests that use the XCTest framework. Apply it for XCTestCase classes, setUp and tearDown, XCTAssert assertions, XCTestExpectation, async tests in XCTest, UI tests, performance tests, legacy test suites, and codebases that are not yet migrated to Swift Testing.
---

# XCTest

## Goal

Write and maintain tests using Apple's XCTest framework for projects that already rely on XCTest or must continue supporting it.

Use this skill when the user asks for XCTest specifically, when a test target imports XCTest, or when migration to Swift Testing is not requested.

## Imports

Use:

```swift
import XCTest
@testable import AppModule
```

XCTest tests usually subclass `XCTestCase`.

```swift
final class UserFormatterTests: XCTestCase {
    func testFormatsDisplayName() {
        let user = User(firstName: "Ada", lastName: "Lovelace")

        XCTAssertEqual(user.displayName, "Ada Lovelace")
    }
}
```

## Test Case Structure

Use one `XCTestCase` subclass per feature, type, service, view model, or behavior group.

Good names:

```text
AuthenticationViewModelTests
SettingsStoreTests
ProfileFormattingTests
SearchServiceTests
```

Keep test methods focused on one behavior.

## Naming Rules

XCTest method names must begin with `test`.

Good:

```swift
func testSubmitIsDisabledWhenEmailIsInvalid()
func testFetchProfileReturnsDecodedProfile()
func testLogoutClearsSession()
```

Avoid:

```swift
func test1()
func testSuccess()
func testButton()
```

## Setup and Teardown

Use `setUp()` and `tearDown()` for repeated setup.

```swift
final class SettingsStoreTests: XCTestCase {
    private var store: SettingsStore!

    override func setUp() {
        super.setUp()
        store = SettingsStore(storage: .inMemory)
    }

    override func tearDown() {
        store = nil
        super.tearDown()
    }

    func testPersistsSelectedTheme() {
        store.selectedTheme = .dark

        XCTAssertEqual(store.selectedTheme, .dark)
    }
}
```

Prefer local setup inside the test when it improves clarity.

Use `setUpWithError()` and `tearDownWithError()` when setup can throw.

```swift
override func setUpWithError() throws {
    database = try TestDatabase.makeInMemory()
}
```

Use async setup only when the project and platform support it.

## Assertions

Use the most specific XCTest assertion.

| Intent | Prefer |
|---|---|
| equality | `XCTAssertEqual` |
| inequality | `XCTAssertNotEqual` |
| boolean true | `XCTAssertTrue` |
| boolean false | `XCTAssertFalse` |
| nil | `XCTAssertNil` |
| not nil | `XCTAssertNotNil` or `XCTUnwrap` |
| thrown error | `XCTAssertThrowsError` |
| no thrown error | `XCTAssertNoThrow` |
| failure marker | `XCTFail` |
| approximate equality | `XCTAssertEqual(_:_:accuracy:)` |

Prefer:

```swift
XCTAssertEqual(items.count, 3)
```

Avoid:

```swift
XCTAssertTrue(items.count == 3)
```

## Optional Values

Use `XCTUnwrap` instead of force unwrapping.

```swift
func testLoadsCurrentUser() throws {
    let user = try XCTUnwrap(store.currentUser)

    XCTAssertEqual(user.id, expectedID)
}
```

Avoid:

```swift
let user = store.currentUser!
```

## Error Testing

Use `XCTAssertThrowsError` when validating errors.

```swift
func testRejectsInvalidEmail() {
    XCTAssertThrowsError(try EmailAddress("invalid")) { error in
        XCTAssertEqual(error as? ValidationError, .invalidEmail)
    }
}
```

Use `XCTAssertNoThrow` only when the absence of an error is the behavior being tested.

## Async Await Tests

Prefer async XCTest methods when available.

```swift
func testFetchesProfile() async throws {
    let service = ProfileService(client: .mockSuccess)

    let profile = try await service.fetchProfile(id: "123")

    XCTAssertEqual(profile.name, "Ada")
}
```

Do not use expectations for async/await APIs unless required by the code under test.

## Expectations for Callback APIs

Use expectations for callback-based APIs.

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

Rules:

- Use clear expectation descriptions.
- Keep timeouts short but realistic.
- Fulfill expectations exactly once.
- Avoid sleeping in tests.
- Prefer dependency-controlled callbacks over real network timing.

## UI Tests

Use XCTest UI tests for end-to-end user flows.

```swift
final class LoginUITests: XCTestCase {
    func testLoginButtonIsDisabledForInvalidEmail() {
        let app = XCUIApplication()
        app.launch()

        app.textFields["Email"].tap()
        app.textFields["Email"].typeText("invalid")

        XCTAssertFalse(app.buttons["Log In"].isEnabled)
    }
}
```

UI testing rules:

- Use stable accessibility identifiers.
- Avoid relying on visible text when localization changes matter.
- Keep UI tests focused on critical flows.
- Avoid testing every visual detail through UI tests.
- Reset app state before each test.

## Performance Tests

Use XCTest performance tests for measurable operations.

```swift
func testSearchPerformance() {
    measure {
        _ = searchIndex.results(for: "swift")
    }
}
```

Use performance tests for algorithms, parsing, indexing, and data transformations. Avoid performance tests for unstable network or UI timing unless the environment is controlled.

## SwiftUI Testing Scope

Use XCTest for SwiftUI projects when:

- the existing target already uses XCTest
- UI tests use `XCTestCase` and `XCUIApplication`
- snapshot libraries are XCTest-based
- the app supports older toolchains without Swift Testing
- migration is not requested

Test view models, services, reducers, stores, and state transformations in unit tests. Use UI tests sparingly for end-to-end flows.

## Test Isolation

Ensure tests are independent:

- Avoid shared mutable state.
- Reset singletons and dependency containers.
- Use in-memory stores.
- Use mock services.
- Avoid real network calls.
- Avoid dependence on test order.
- Clean up temporary files.

## Review Checklist

When reviewing XCTest code:

1. Confirm test classes subclass `XCTestCase`.
2. Confirm test methods begin with `test`.
3. Confirm assertions are specific.
4. Confirm optionals use `XCTUnwrap` instead of force unwraps.
5. Confirm async/await tests do not use expectations unnecessarily.
6. Confirm callback tests use expectations correctly.
7. Confirm setup and teardown do not hide important test details.
8. Confirm tests are isolated and deterministic.
9. Confirm UI tests use accessibility identifiers.
10. Confirm performance tests measure stable operations.


## Accuracy Template

When producing structured output, use `template.md` in this skill directory as the response pattern. Adapt the template to the user's specific task and omit irrelevant sections.
