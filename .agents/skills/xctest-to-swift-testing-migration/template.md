# Accuracy Template

Use this file when applying the skill to produce consistent, reviewable results. Fill the sections that are relevant to the user's task and omit sections that do not apply.


## Task Intake

- XCTest file/class to migrate:
- Target module:
- Migration scope: single test / file / target
- Keep XCTest tests that require UI/performance support: yes/no
- Existing setup/teardown behavior:

## Migration Mapping

| XCTest pattern | Swift Testing pattern | Notes |
|---|---|---|
| `XCTestCase` class | `@Suite struct` | remove inheritance |
| `func testExample()` | `@Test func example()` | display name optional |
| `XCTAssertEqual(a, b)` | `#expect(a == b)` | preserve failure meaning |
| `XCTAssertNotNil(value)` + unwrap | `try #require(value)` | use when needed to continue |
| `setUpWithError` | `init() throws` or helper factory | keep isolation |
| `tearDownWithError` | `deinit` or explicit cleanup | prefer isolated temp resources |
| async XCTest | async Swift Testing function | use `async throws` |

## Migration Output Format

```text
Migration Summary
- Converted: <tests>
- Kept in XCTest: <tests and reasons>
- Behavior preserved: <notes>
- Follow-up needed: <notes>
```

Then provide the migrated Swift file.

## Before/After Template

```swift
// Before: XCTest
final class ExampleTests: XCTestCase {
    func testValue() throws {
        XCTAssertEqual(value, expected)
    }
}

// After: Swift Testing
@Suite("Example")
struct ExampleTests {
    @Test("Value")
    func value() throws {
        #expect(value == expected)
    }
}
```

## Accuracy Checklist

- Preserve test behavior before changing style.
- Do not migrate UI tests or performance tests unless the user explicitly asks and the replacement is suitable.
- Replace `XCTUnwrap` with `try #require` when the value is needed to continue.
- Replace assertion families with equivalent `#expect` expressions.
- Convert repeated similar tests to parameterized tests when it improves clarity.
- Keep migrated tests isolated and parallel-safe.
