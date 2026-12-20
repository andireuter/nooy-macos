---
name: swiftui-atomic-templates-pages
description: Use this skill when designing, implementing, or reviewing SwiftUI templates and pages across iOS, iPadOS, and macOS. Apply it to app screens, windows, navigation structures, split views, settings pages, document pages, and adaptive layouts derived from Figma.
---

# SwiftUI Atomic Templates and Pages

## Goal

Define SwiftUI templates and pages that turn Atomic Design components into real app flows across iOS, iPadOS, and macOS.

Templates describe reusable layout structure. Pages are concrete screens or windows with real content, state, navigation, and actions.

## Template rule

A template should define layout and slots, not final business content.

Good templates:

- Navigation stack template
- Split-view template
- Settings template
- Search results template
- Document editor template
- Onboarding template
- Detail page template

## Page rule

A page should bind real state, data, navigation, and actions into a template or organism composition.

Good pages:

- Account settings page
- Profile page
- Document browser page
- Editor page
- Search results page
- Preferences window page

## Platform navigation

### iOS

Prefer:

```swift
NavigationStack {
    ContentView()
        .navigationTitle("Title")
}
```

### iPadOS

Prefer adaptive split view for sidebar/detail flows:

```swift
NavigationSplitView {
    SidebarView(selection: $selection)
} detail: {
    DetailView(selection: selection)
}
```

### macOS

Prefer platform-appropriate split views, windows, toolbars, sidebars, tables, and commands.

```swift
NavigationSplitView {
    SidebarView(selection: $selection)
} detail: {
    EditorView(document: selectedDocument)
}
.toolbar {
    ToolbarItem {
        Button("New") { createDocument() }
    }
}
```

## Figma template naming

Use:

```text
Templates / Navigation Stack
Templates / Split View
Templates / Settings Layout
Templates / Document Editor
Templates / Search Results
Templates / Modal Sheet
Templates / Preferences Window
```

## Figma page naming

Use:

```text
Pages / Account Settings
Pages / Profile Detail
Pages / Document Browser
Pages / Editor
Pages / Preferences
Pages / Search Results
```

## Slot rules

Templates should expose slots for flexible content.

Examples:

```text
Sidebar
Detail
Toolbar Leading
Toolbar Trailing
Content
Footer Actions
Inspector
```

In SwiftUI these usually map to `@ViewBuilder` parameters or nested connected Code Connect snippets.

## Code Connect guidance

For template components, Code Connect snippets should emit the surrounding SwiftUI structure.

Example:

```swift
NavigationSplitView {
    /* Sidebar */
} detail: {
    /* Detail */
}
```

For page components, snippets may emit a concrete page view if the app architecture contains one.

Example:

```swift
AccountSettingsPage(viewModel: viewModel)
```

Only emit custom page types when the app architecture or task explicitly expects them.

## Review checklist

- Templates separate structure from content.
- Pages include state, data, navigation, and actions.
- iPhone, iPad, and Mac layout behavior is explicit.
- Figma slots map to flexible SwiftUI content.
- Navigation and toolbars use native SwiftUI APIs.
- Code Connect snippets do not flatten templates into visual-only stacks.


## Accuracy Template

When producing structured output, use `template.md` in this skill directory as the response pattern. Adapt the template to the user's specific task and omit irrelevant sections.
