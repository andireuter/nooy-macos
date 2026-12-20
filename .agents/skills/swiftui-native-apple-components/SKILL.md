---
name: swiftui-native-apple-components
description: Use this skill when implementing, reviewing, or refactoring SwiftUI interfaces from Figma designs, screenshots, product specs, or Code Connect snippets across iOS, iPadOS, and macOS. Prefer native Apple SwiftUI controls and modifiers over custom components unless native controls cannot express the required behavior, accessibility, platform behavior, or interaction.
---

# SwiftUI Native Apple Components

## Goal

Implement SwiftUI UI with native Apple components first across iOS, iPadOS, and macOS.

Use platform behavior, accessibility, Dynamic Type, localization, system appearance, keyboard support, pointer support, and adaptive layout by default.

## Core rule

Prefer native SwiftUI controls and modifiers over custom components.

Do not create custom controls simply because a Figma component has a visual style.

## Preferred native components

| Intent | Prefer |
|---|---|
| Action | `Button` |
| Text input | `TextField` |
| Password input | `SecureField` |
| Multiline input | `TextEditor` |
| Boolean setting | `Toggle` |
| Choice | `Picker`, `Menu` |
| Date/time input | `DatePicker` |
| Numeric adjustment | `Stepper`, `Slider` |
| Collection | `List` |
| macOS tabular data | `Table` |
| Settings/data entry | `Form` |
| Grouping | `Section` |
| Drill-down navigation | `NavigationStack` |
| Sidebar/detail | `NavigationSplitView` |
| Toolbar action | `ToolbarItem` |
| Icon and text | `Label` |
| Symbol | `Image(systemName:)` |
| Loading | `ProgressView` |
| Contextual actions | `Menu`, `.swipeActions` where available |
| Alert | `.alert` |
| Confirmation | `.confirmationDialog` |
| Modal sheet | `.sheet` |
| Popover | `.popover` |

## Native modifier priority

Before creating a custom component, try native modifiers:

```swift
.buttonStyle(...)
.controlSize(...)
.tint(...)
.font(...)
.foregroundStyle(...)
.disabled(...)
.listStyle(...)
.formStyle(...)
.toolbar(...)
.navigationTitle(...)
.presentationDetents(...)
.accessibilityLabel(...)
.accessibilityHint(...)
.accessibilityValue(...)
```

## Button rules

Prefer:

```swift
Button("Continue") {
    viewModel.continue()
}
.buttonStyle(.borderedProminent)
```

For destructive actions:

```swift
Button("Delete", role: .destructive) {
    viewModel.delete()
}
```

Avoid:

```swift
PrimaryButton(title: "Continue")
```

unless the app already has `PrimaryButton` and the task explicitly requires it.

## Text input rules

Prefer:

```swift
TextField("Email", text: $email)
    .textContentType(.emailAddress)
```

For iOS/iPadOS keyboard behavior, add appropriate keyboard modifiers:

```swift
.keyboardType(.emailAddress)
.textInputAutocapitalization(.never)
```

For macOS, do not add touch-keyboard assumptions unless the shared code safely supports them.

## Toggle rules

Prefer:

```swift
Toggle("Notifications", isOn: $notificationsEnabled)
```

Do not create custom switch implementations.

## Picker rules

Prefer:

```swift
Picker("Priority", selection: $priority) {
    Text("Low").tag(Priority.low)
    Text("Medium").tag(Priority.medium)
    Text("High").tag(Priority.high)
}
```

Use segmented style only when appropriate:

```swift
.pickerStyle(.segmented)
```

## List, Table, and Form rules

Use `List` for collections.

Use `Table` for macOS tabular data when appropriate.

Use `Form` for settings and data entry.

```swift
Form {
    Section("Account") {
        TextField("Name", text: $name)
        Toggle("Newsletter", isOn: $newsletter)
    }
}
```

Avoid manually rebuilding settings screens with `ScrollView` and `VStack` unless the design cannot be expressed with `Form`.

## Navigation rules

Use `NavigationStack` for standard drill-down navigation.

Use `NavigationSplitView` for sidebar/detail layouts on iPadOS and macOS when appropriate.

## macOS specifics

For macOS:

- Prefer sidebars, inspectors, toolbars, menus, keyboard shortcuts, and tables when they match the product pattern.
- Avoid iOS-only assumptions such as touch-only interaction or fixed mobile widths.
- Preserve keyboard navigation and focus behavior.
- Use popovers, menus, and sheets in platform-appropriate ways.
- Prefer `Table` for dense tabular information.

## Custom component decision tree

Create a custom SwiftUI `View` only when at least one is true:

1. The component combines multiple native controls.
2. The component manages meaningful layout or state.
3. The component is reused across multiple screens or platforms.
4. The component exists in the app design system.
5. Code Connect explicitly maps the Figma component to it.
6. Native SwiftUI cannot express the required behavior.

Do not create a custom component only to apply color, padding, corner radius, or font.

## Review checklist

- Replace unnecessary custom controls with native SwiftUI controls.
- Replace tap gestures on text/images with `Button` where appropriate.
- Replace custom switches with `Toggle`.
- Replace custom dropdowns with `Picker` or `Menu`.
- Replace custom alerts with `.alert` or `.confirmationDialog`.
- Replace custom modals with `.sheet` or `.popover`.
- Confirm iOS, iPadOS, and macOS platform behavior is preserved.
- Confirm accessibility, Dynamic Type, localization, and appearance modes are preserved.


## Accuracy Template

When producing structured output, use `template.md` in this skill directory as the response pattern. Adapt the template to the user's specific task and omit irrelevant sections.
