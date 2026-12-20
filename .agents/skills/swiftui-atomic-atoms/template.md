# Accuracy Template

Use this file when applying the skill to produce consistent, reviewable results. Fill the sections that are relevant to the user's task and omit sections that do not apply.


## Task Intake

- Atom name:
- Target platform(s): iOS / iPadOS / macOS
- Source design:
- Native SwiftUI candidate:
- Existing design tokens:

## Atom Decision Template

| Question | Answer |
|---|---|
| Can this be a native SwiftUI control? | `<yes/no>` |
| Required native control | `<Button/TextField/Toggle/etc.>` |
| Required modifiers | `<buttonStyle/controlSize/tint/etc.>` |
| Requires custom View? | `<yes/no>` |
| Reason if custom | `<specific behavior/composition>` |

## Preferred Output

```swift
// Prefer native SwiftUI first
Button("Title") {
    // action
}
.buttonStyle(.borderedProminent)
```

## File Suggestion Template

```text
Sources/<Feature>/Atoms/<AtomName>.swift
```

Only suggest a file when a custom atom is justified. Otherwise output inline SwiftUI usage.

## Accuracy Checklist

- Prefer `Button`, `TextField`, `SecureField`, `Toggle`, `Picker`, `Label`, `Image(systemName:)`, `ProgressView`, `Slider`, `Stepper`, `DatePicker`.
- Avoid `PrimaryButton`, `CustomTextField`, `CustomToggle`, or similar wrappers unless justified.
- Use semantic roles such as `Button(role: .destructive)`.
- Include accessibility only when native visible labels are insufficient.
