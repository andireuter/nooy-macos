---
name: swiftui-atomic-atoms
description: Use this skill when creating or reviewing atom-level SwiftUI and Figma components across iOS, iPadOS, and macOS. Apply it to primitive controls such as Button, TextField, Toggle, Picker, Label, Image(systemName:), ProgressView, Slider, Stepper, and small display elements.
---

# SwiftUI Atomic Atoms

## Goal

Define atom-level components in a SwiftUI design system without replacing native Apple controls unnecessarily.

Atoms should be semantically named, accessible, platform-aware, and easy to connect through Figma Code Connect.

## Atom rule

Use native SwiftUI controls first.

A Figma atom can map directly to a native SwiftUI component. It does not always need a custom SwiftUI `View`.

## Preferred atom mappings

| Figma atom | Preferred SwiftUI |
|---|---|
| Button | `Button` |
| Text Field | `TextField` |
| Secure Field | `SecureField` |
| Multiline Text | `TextEditor` |
| Toggle | `Toggle` |
| Picker | `Picker` |
| Date Picker | `DatePicker` |
| Slider | `Slider` |
| Stepper | `Stepper` |
| Label | `Label` |
| Symbol | `Image(systemName:)` |
| Progress | `ProgressView` |
| Menu Action | `Menu` |

## Button atom

Prefer:

```swift
Button("Save") {
    viewModel.save()
}
.buttonStyle(.borderedProminent)
.controlSize(.regular)
```

Use platform-aware button styles. macOS may use bordered styles and toolbar placements differently than iOS.

Avoid:

```swift
PrimaryButton(title: "Save")
```

unless the app design system intentionally defines it.

## Text input atom

Prefer:

```swift
TextField("Email", text: $email)
    .textContentType(.emailAddress)
    .keyboardType(.emailAddress)
```

For macOS, avoid iOS-only keyboard modifiers unless conditionally compiled or harmless in context.

Prefer:

```swift
SecureField("Password", text: $password)
```

for passwords.

## Toggle atom

Prefer:

```swift
Toggle("Notifications", isOn: $notificationsEnabled)
```

Do not draw a custom switch unless platform behavior truly cannot satisfy the design.

## Picker atom

Prefer:

```swift
Picker("Filter", selection: $filter) {
    Text("All").tag(Filter.all)
    Text("Open").tag(Filter.open)
}
```

Use `.pickerStyle(.segmented)` only when the design and platform pattern call for it.

## Symbol atom

Prefer SF Symbols via:

```swift
Image(systemName: "square.and.pencil")
```

Use asset images only when the symbol does not exist or brand/product imagery is required.

## Figma atom property rules

Use properties that map to SwiftUI behavior:

```text
Title: string
Disabled: boolean
Role: normal | destructive | cancel
Size: mini | small | regular | large
Variant: prominent | bordered | plain
Symbol: instance swap or string token
```

Avoid visual-only properties such as:

```text
Blue: boolean
Rounded: boolean
Looks Large: boolean
```

## Review checklist

- Native SwiftUI controls are preferred.
- Atom names are semantic.
- Figma properties map to SwiftUI parameters or modifiers.
- Accessibility and Dynamic Type are preserved.
- macOS-specific behavior is not ignored.
- Custom wrappers are justified by behavior or reuse, not visual styling alone.


## Accuracy Template

When producing structured output, use `template.md` in this skill directory as the response pattern. Adapt the template to the user's specific task and omit irrelevant sections.
