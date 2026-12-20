---
name: swiftui-atomic-design
description: Use this skill when organizing SwiftUI interfaces and Figma libraries with Atomic Design across iOS, iPadOS, and macOS. Apply it when mapping components into atoms, molecules, organisms, templates, and pages, or when deciding whether a SwiftUI element should remain native or become a reusable custom View.
---

# SwiftUI Atomic Design

## Goal

Use Atomic Design to organize SwiftUI UI systems across Apple platforms while preserving native SwiftUI behavior.

Atomic Design is a classification and composition model. It must not force every small UI element into a custom SwiftUI wrapper.

## Platforms

Apply to:

- iOS
- iPadOS
- macOS
- shared SwiftUI component libraries
- Figma design systems
- Figma Code Connect
- Codex implementation workflows

## Core principle

A SwiftUI atom can be a native control plus modifiers.

Prefer:

```swift
Button("Continue") {
    viewModel.continue()
}
.buttonStyle(.borderedProminent)
```

Avoid creating a custom `PrimaryButton` only to apply color, padding, or font.

## Atomic levels

### Atoms

Smallest reusable controls or display elements.

Examples:

- Button
- Text field
- Secure field
- Toggle
- Picker
- Label
- Symbol
- Badge
- Avatar
- Progress indicator

### Molecules

Small combinations of atoms that perform one focused function.

Examples:

- Search field row
- Form field row
- Settings row
- Sidebar row
- Toolbar button group
- Validation message row

### Organisms

Larger interface sections composed from atoms and molecules.

Examples:

- Settings form
- Sidebar
- Inspector panel
- Profile header
- Content list
- Detail panel
- Toolbar area

### Templates

Reusable layouts without final content.

Examples:

- Navigation stack template
- Split-view template
- Settings template
- Document editor template
- Master-detail template

### Pages

Concrete screens or windows with real data, state, navigation, and actions.

Examples:

- Account settings
- Profile detail
- Document browser
- Editor window
- Search results

## Platform mapping

| Platform concern | Preferred SwiftUI structure |
|---|---|
| iPhone drill-down navigation | `NavigationStack` |
| iPad sidebar/detail | `NavigationSplitView` |
| macOS sidebar/detail | `NavigationSplitView` |
| Settings/data entry | `Form` + `Section` |
| Collections | `List` |
| macOS tables | `Table` when appropriate |
| Toolbars | `.toolbar` + `ToolbarItem` |
| Actions | `Button`, `Menu`, keyboard shortcuts where appropriate |

## Naming convention

Use slash-based Figma names and matching conceptual skill names:

```text
Atoms / Button
Atoms / Text Field
Molecules / Settings Row
Molecules / Search Field
Organisms / Settings Form
Organisms / Sidebar
Templates / Split View
Pages / Account Settings
```

Avoid names based only on appearance:

```text
Blue Rounded Button
Gray Input Rectangle
Fancy Toggle
Big Desktop Panel
```

## Custom View decision rule

Before creating a custom SwiftUI view, check:

1. Can this be expressed as a native control?
2. Can native modifiers express the styling?
3. Is this repeated across screens or platforms?
4. Does it compose multiple controls?
5. Does it manage behavior or state?
6. Does Code Connect explicitly map to a custom component?

Create a custom view only when composition, behavior, or reuse justifies it.

## Review checklist

- Native controls are not unnecessarily wrapped.
- Atomic levels describe composition accurately.
- iOS, iPadOS, and macOS differences are handled explicitly.
- Figma components use semantic names.
- Code Connect snippets reinforce native SwiftUI usage.
- Templates and pages own layout, navigation, state, and platform adaptation.


## Accuracy Template

When producing structured output, use `template.md` in this skill directory as the response pattern. Adapt the template to the user's specific task and omit irrelevant sections.
