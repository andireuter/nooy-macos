---
name: swiftui-atomic-molecules
description: Use this skill when composing atom-level SwiftUI controls into reusable molecules across iOS, iPadOS, and macOS. Apply it to settings rows, form fields, search fields, sidebar rows, toolbar groups, validation rows, and compact reusable UI groups.
---

# SwiftUI Atomic Molecules

## Goal

Create molecule-level SwiftUI components that compose native atoms into focused reusable UI groups.

A molecule should have a clear responsibility and should usually compose multiple atoms or add meaningful behavior.

## Good molecule candidates

- Settings row
- Form field with validation message
- Search field with clear action
- Sidebar item row
- Toolbar action group
- Profile summary row
- File row
- Inspector property row
- Empty-state action group

## Molecule rule

Create a custom molecule when it coordinates multiple atoms, repeated layout, validation, state, or behavior.

Do not create a molecule just to restyle a single native control.

## Example: settings toggle row

```swift
struct SettingsToggleRow: View {
    let title: LocalizedStringKey
    let subtitle: LocalizedStringKey?
    @Binding var isOn: Bool

    var body: some View {
        Toggle(isOn: $isOn) {
            VStack(alignment: .leading) {
                Text(title)

                if let subtitle {
                    Text(subtitle)
                        .font(.footnote)
                        .foregroundStyle(.secondary)
                }
            }
        }
    }
}
```

This is acceptable because the molecule composes label structure and toggle behavior.

## Example: form field with validation

```swift
struct ValidatedTextField: View {
    let title: LocalizedStringKey
    @Binding var text: String
    let message: LocalizedStringKey?

    var body: some View {
        VStack(alignment: .leading, spacing: 4) {
            TextField(title, text: $text)

            if let message {
                Text(message)
                    .font(.footnote)
                    .foregroundStyle(.red)
            }
        }
    }
}
```

Use this only when validation presentation is repeated and meaningful.

## Platform guidance

For iOS and iPadOS:

- Molecules often live inside `List`, `Form`, `Section`, or `NavigationStack`.
- Keep touch targets large enough.
- Avoid fixed heights that break Dynamic Type.

For macOS:

- Molecules may live inside sidebars, inspectors, toolbars, tables, or forms.
- Consider pointer, keyboard, menu, and command behavior.
- Avoid iOS-only layout assumptions.

## Figma molecule naming

Use:

```text
Molecules / Settings Toggle Row
Molecules / Form Field
Molecules / Search Field
Molecules / Sidebar Row
Molecules / Toolbar Group
Molecules / Inspector Property Row
```

Avoid:

```text
Molecules / Gray Row
Molecules / Big Search Box
Molecules / Desktop Thing
```

## Figma properties

Good molecule properties:

```text
Title: string
Subtitle: string
Value: string
State: default | error | disabled
Accessory: none | chevron | button | menu
Selected: boolean
Platform: shared | iOS | iPadOS | macOS
```

## Code Connect guidance

Molecule Code Connect snippets may emit custom SwiftUI views when those views exist or should exist.

Good:

```swift
SettingsToggleRow(
    title: "Notifications",
    subtitle: "Receive account updates",
    isOn: $notificationsEnabled
)
```

Bad when only styling a single native control:

```swift
CustomToggle(title: "Notifications", isOn: $notificationsEnabled)
```

## Review checklist

- The molecule has a clear responsibility.
- It composes atoms or adds real behavior.
- It does not hide native accessibility.
- It works across the intended Apple platforms.
- Figma properties map cleanly to SwiftUI parameters.
- Code Connect snippets do not invent unnecessary custom views.


## Accuracy Template

When producing structured output, use `template.md` in this skill directory as the response pattern. Adapt the template to the user's specific task and omit irrelevant sections.
