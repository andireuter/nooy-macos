# Accuracy Template

Use this file when applying the skill to produce consistent, reviewable results. Fill the sections that are relevant to the user's task and omit sections that do not apply.


## Task Intake

- Molecule name:
- Target platform(s): iOS / iPadOS / macOS
- Composed atoms/native controls:
- Reuse scenarios:
- State/binding requirements:

## Molecule Composition Template

| Part | Native SwiftUI/control | Prop or binding | Notes |
|---|---|---|---|
| `<label>` | `<Text/Label>` | `<title>` | `<notes>` |
| `<control>` | `<Toggle/TextField/Button>` | `<@Binding>` | `<notes>` |

## SwiftUI Skeleton

```swift
struct <MoleculeName>: View {
    var body: some View {
        // Compose native SwiftUI controls here.
    }
}
```

## Output Format

```text
Molecule: <Name>
Purpose: <one sentence>
Composes: <native controls/atoms>
Custom View justified because: <reuse/composition/state>
Platform notes: <iOS/iPadOS/macOS differences>
```

## Accuracy Checklist

- A molecule must combine multiple controls, labels, state, or meaningful layout.
- Do not create a molecule only to apply styling to a single native control.
- Use `@Binding` for external mutable state.
- Keep actions injected as closures.
- Preserve native focus, keyboard, accessibility, and platform interaction behavior.
