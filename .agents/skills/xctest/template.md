# Accuracy Template

Use this file when applying the skill to produce consistent, reviewable results. Fill the sections that are relevant to the user's task and omit sections that do not apply.


## Task Intake

- Code under test:
- Test target/module:
- Test type: unit / integration / UI / performance
- XCTest APIs already used:
- Async expectations needed: yes/no

## XCTest Test Plan

| Behavior | XCTest method | Assertions | Setup needed | Notes |
|---|---|---|---|---|
| `<behavior>` | `test_<name>` | `<XCTAssert...>` | `<setUp>` | `<async/performance/UI>` |

## Preferred XCTest Skeleton

```swift
import XCTest
@testable import <ModuleName>

final class <Feature>Tests: XCTestCase {
    override func setUpWithError() throws {
        try super.setUpWithError()
    }

    override func tearDownWithError() throws {
        try super.tearDownWithError()
    }

    func test_<behavior>() throws {
        // Arrange

        // Act

        // Assert
        XCTAssertTrue(true)
    }
}
```

## Async XCTest Skeleton

```swift
func test_<behavior>() async throws {
    let result = try await subject.load()
    XCTAssertEqual(result, expected)
}
```

## Accuracy Checklist

- Use `XCTestCase` and `XCTAssert...` APIs for XCTest code.
- Use `XCTUnwrap` when the test cannot proceed with nil.
- Use `expectation` / `fulfillment` only when direct async/await is not suitable.
- Keep UI tests in XCTest unless the user explicitly asks otherwise.
- Keep performance tests in XCTest unless a supported alternative is explicitly required.
