# Accuracy Template

Use this file when applying the skill to produce consistent, reviewable results. Fill the sections that are relevant to the user's task and omit sections that do not apply.


## Task Intake

- UI intent:
- Target platform(s): iOS / iPadOS / macOS
- Design source:
- Existing custom components available:
- Required behavior/accessibility:

## Native Component Selection

| Intent | Preferred SwiftUI | Modifiers to try first | Custom needed? |
|---|---|---|---|
| action | `Button` | `.buttonStyle`, `.controlSize`, `.tint`, `role` | no by default |
| input | `TextField` / `SecureField` | keyboard/content/focus modifiers | no by default |
| boolean | `Toggle` | `.toggleStyle`, `.disabled` | no by default |
| choices | `Picker` / `Menu` | `.pickerStyle` | no by default |
| collection | `List` | `.listStyle`, `.swipeActions` | no by default |
| settings | `Form` / `Section` | `.formStyle` | no by default |
| navigation | `NavigationStack` / `NavigationSplitView` | `.toolbar`, `.navigationTitle` | no by default |

## Output Format

```text
Recommended native component: <Component>
Reason: <why this matches platform behavior>
Modifiers: <native modifiers>
Custom view required: <yes/no>
Accessibility notes: <notes>
Platform notes: <iOS/iPadOS/macOS>
```

## SwiftUI Snippet

```swift
// Native SwiftUI implementation first
```

## Accuracy Checklist

- Do not replace native controls with custom views for visual styling only.
- Prefer system symbols through `Image(systemName:)` when matching SF Symbols intent.
- Preserve keyboard navigation and focus on macOS/iPadOS.
- Preserve Dynamic Type, localization, VoiceOver, dark mode, and high contrast.
