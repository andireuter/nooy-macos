# Accuracy Template

Use this file when applying the skill to produce consistent, reviewable results. Fill the sections that are relevant to the user's task and omit sections that do not apply.


## Task Intake

- Code under test:
- Test target/module:
- Behavior to verify:
- Async/concurrency involved: yes/no
- Parameterized inputs needed: yes/no
- Tags/traits needed: yes/no

## Swift Testing Test Plan

| Behavior | Test name | Inputs | Expected result | Notes |
|---|---|---|---|---|
| `<behavior>` | `<test name>` | `<values>` | `<expectation>` | `<async/throws/tags>` |

## Preferred Test Skeleton

```swift
import Testing
@testable import <ModuleName>

@Suite("<Feature>")
struct <Feature>Tests {
    @Test("<behavior>")
    func <testName>() async throws {
        // Arrange

        // Act

        // Assert
        #expect(true)
    }
}
```

## Parameterized Test Skeleton

```swift
@Test("<behavior>", arguments: [
    <value1>,
    <value2>
])
func <testName>(input: <Type>) {
    #expect(<condition>)
}
```

## Accuracy Checklist

- Use `import Testing`, not XCTest, for new Swift Testing code.
- Use `#expect` for recoverable expectations.
- Use `#require` when the test cannot continue without a value.
- Make tests isolated and safe for parallel execution.
- Prefer clear display names in `@Test` when readability improves.
- Use traits/tags only when they help selection, organization, or runtime behavior.
