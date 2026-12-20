---
name: figma-swiftui-design-system
description: Use this skill when creating, organizing, reviewing, or refactoring Figma design systems for SwiftUI apps across iOS, iPadOS, and macOS. Apply it when designing Apple platform components, mapping Figma components to native SwiftUI controls, preparing components for Figma Code Connect, or making Figma MCP output useful for Codex.
---

# Figma SwiftUI Design System

## Goal

Create Figma components that map clearly to SwiftUI implementation across Apple platforms.

The Figma library should communicate semantic platform intent, not just visual appearance.

## Scope

Apply to:

- iOS
- iPadOS
- macOS
- SwiftUI
- Atomic Design
- Figma Code Connect
- Figma MCP
- Codex design-to-code workflows

## Core rule

Design Figma components so their intended SwiftUI implementation is obvious.

Prefer Figma components that map to native SwiftUI controls.

## Component naming

Use semantic Atomic Design names.

Good:

```text
Atoms / Button
Atoms / Text Field
Atoms / Secure Field
Atoms / Toggle
Atoms / Picker
Atoms / Label
Atoms / Symbol
Molecules / Settings Row
Molecules / Search Field
Organisms / Settings Form
Organisms / Sidebar
Organisms / Inspector Panel
Templates / Navigation Stack
Templates / Split View
Templates / Preferences Window
Pages / Account Settings
Pages / Document Editor
```

Avoid:

```text
Blue Rounded Button
White Input Rectangle
Fancy Switch
Header Thing
Desktop Box Layout
```

## Apple-native mapping

| Figma component | Preferred SwiftUI output |
|---|---|
| `Atoms / Button` | `Button` |
| `Atoms / Text Field` | `TextField` |
| `Atoms / Secure Field` | `SecureField` |
| `Atoms / Toggle` | `Toggle` |
| `Atoms / Picker` | `Picker` |
| `Atoms / Segmented Picker` | `Picker` + `.pickerStyle(.segmented)` |
| `Atoms / Symbol` | `Image(systemName:)` |
| `Atoms / Label` | `Label` |
| `Atoms / Progress` | `ProgressView` |
| `Organisms / List` | `List` |
| `Organisms / Table` | `Table` on macOS when appropriate |
| `Organisms / Form` | `Form` |
| `Templates / Navigation Stack` | `NavigationStack` |
| `Templates / Split View` | `NavigationSplitView` |
| `Presentation / Sheet` | `.sheet` |
| `Presentation / Popover` | `.popover` |
| `Presentation / Alert` | `.alert` |
| `Presentation / Confirmation Dialog` | `.confirmationDialog` |

## Component property rules

Use Figma component properties that map directly to SwiftUI configuration.

### Button

Recommended properties:

```text
Title: string
Variant: prominent | bordered | plain
Role: normal | destructive | cancel
Size: mini | small | regular | large
Disabled: boolean
Symbol: instance swap or token
Platform: shared | iOS | iPadOS | macOS
```

### Text Field

Recommended properties:

```text
Label: string
Placeholder: string
Input Type: text | email | password | number | search
Disabled: boolean
Required: boolean
Error: boolean
Platform: shared | iOS | iPadOS | macOS
```

### Sidebar row

Recommended properties:

```text
Title: string
Symbol: string
Selected: boolean
Badge: string
Platform: iPadOS | macOS | shared
```

### Inspector property row

Recommended properties:

```text
Label: string
Value: string
Control: textField | picker | toggle | stepper | slider
Platform: macOS | iPadOS | shared
```

## Slot rules

Use Figma slots for flexible areas.

Examples:

```text
Form Section / Content
List Row / Accessory
Card / Content
Toolbar / Leading
Toolbar / Trailing
Split View / Sidebar
Split View / Detail
Inspector / Content
Sheet / Content
```

Slots should map to SwiftUI `@ViewBuilder` content or nested connected snippets when a custom container is justified.

## Platform rules

### iOS

- Prefer touch-friendly controls.
- Model drill-down navigation with navigation-stack components.
- Use form/list semantics for standard screens.

### iPadOS

- Prefer adaptive layouts.
- Model sidebars and detail panels explicitly.
- Use split-view templates for large screens.

### macOS

- Model sidebars, inspectors, toolbars, tables, popovers, menus, and preferences windows explicitly.
- Avoid mobile-only component assumptions.
- Include keyboard and pointer affordances where relevant.

## Token rules

Use tokens for recurring values:

```text
color/background
color/foreground
color/tint
color/semantic
spacing
radius
font
shadow
```

Do not create separate components for token changes that should be variants or properties.

## MCP instructions

For the whole SwiftUI library:

```text
For SwiftUI implementation across iOS, iPadOS, and macOS, prefer native Apple SwiftUI controls and platform behavior. Use Button, TextField, SecureField, Toggle, Picker, List, Table, Form, NavigationStack, NavigationSplitView, ToolbarItem, Label, Image(systemName:), ProgressView, Menu, sheet, popover, alert, and confirmationDialog before creating custom SwiftUI views.
```

For Button:

```text
Implement this component with SwiftUI Button. Use buttonStyle, controlSize, tint, role, disabled, and accessibility modifiers before creating a custom button view.
```

For macOS sidebar:

```text
Implement this as a platform-appropriate SwiftUI sidebar, typically inside NavigationSplitView. Preserve selection, keyboard navigation, and toolbar integration.
```

## Review checklist

- Components have semantic Atomic Design names.
- Component properties map to SwiftUI configuration.
- Native Apple controls are preferred.
- Variants represent behavior, not arbitrary visuals.
- Slots are used for flexible content.
- iOS, iPadOS, and macOS specifics are represented.
- Components are ready for Code Connect.
- MCP instructions discourage unnecessary custom SwiftUI views.


## Accuracy Template

When producing structured output, use `template.md` in this skill directory as the response pattern. Adapt the template to the user's specific task and omit irrelevant sections.
