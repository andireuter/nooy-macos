# Accuracy Template

Use this file when applying the skill to produce consistent, reviewable results. Fill the sections that are relevant to the user's task and omit sections that do not apply.


## Task Intake

- Figma component or library area:
- Target platform(s): iOS / iPadOS / macOS
- Atomic level:
- Intended SwiftUI native component:
- Required variants/properties/slots:

## Figma Component Spec Template

```text
Component name: <Atomic Level> / <Semantic Name>
SwiftUI mapping: <Button/TextField/Toggle/List/Form/NavigationSplitView/etc.>
Platforms: <iOS/iPadOS/macOS>
Properties:
- <Property>: <type> = <values>
Variants:
- <Variant group>: <values>
Slots:
- <Slot name>: <purpose>
MCP instruction:
- <instruction for Codex>
```

## Property Mapping Table

| Figma property | Type | SwiftUI mapping | Required? |
|---|---|---|---|
| `<Title>` | string | `Button("Title")` / `Text("Title")` | yes |
| `<Disabled>` | boolean | `.disabled(...)` | optional |
| `<Variant>` | enum | `.buttonStyle(...)` / `.pickerStyle(...)` | optional |

## Naming Rules

Prefer names like:

```text
Atoms / Button
Atoms / Text Field
Molecules / Settings Row
Organisms / Settings Form
Templates / Split View
Pages / Account Settings
```

Avoid visual-only names.

## Accuracy Checklist

- Component names must communicate SwiftUI intent.
- Properties must map to real SwiftUI parameters/modifiers.
- Variants must represent stable behavior, not one-off styling.
- Slots must represent flexible child content.
- Include platform-specific notes for macOS, iPadOS, and iOS when behavior differs.
