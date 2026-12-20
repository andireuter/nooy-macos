---
name: swiftui-atomic-organisms
description: Use this skill when creating or reviewing organism-level SwiftUI interface sections across iOS, iPadOS, and macOS. Apply it to settings forms, sidebars, inspector panels, profile headers, content lists, detail panels, toolbars, and larger reusable sections composed from atoms and molecules.
---

# SwiftUI Atomic Organisms

## Goal

Create organism-level SwiftUI components that compose atoms and molecules into larger interface sections.

Organisms should usually represent meaningful app sections or platform containers rather than visual groups alone.

## Good organism candidates

- Settings form
- Account form
- Sidebar
- Inspector panel
- Detail panel
- Profile header
- Document list
- Search results list
- Toolbar area
- Onboarding step

## Organism rule

Prefer native SwiftUI containers for standard platform patterns.

Use:

```swift
Form
List
Section
NavigationStack
NavigationSplitView
Table
ToolbarItem
```

before manually rebuilding platform behavior with `ScrollView`, `VStack`, or custom panels.

## Example: settings form organism

```swift
struct SettingsForm: View {
    @Binding var notificationsEnabled: Bool
    @Binding var username: String

    var body: some View {
        Form {
            Section("Account") {
                TextField("Username", text: $username)
            }

            Section("Notifications") {
                Toggle("Enabled", isOn: $notificationsEnabled)
            }
        }
    }
}
```

## Example: sidebar organism

```swift
struct AppSidebar: View {
    @Binding var selection: SidebarItem?
    let items: [SidebarItem]

    var body: some View {
        List(selection: $selection) {
            ForEach(items) { item in
                Label(item.title, systemImage: item.symbolName)
                    .tag(item)
            }
        }
        .navigationTitle("Sidebar")
    }
}
```

## Platform guidance

### iOS

- Use `NavigationStack` for drill-down flows.
- Prefer `List` and `Form` for standard collection and settings behavior.
- Use `.toolbar` for navigation actions.

### iPadOS

- Use `NavigationSplitView` for sidebar/detail flows.
- Support compact and regular width adaptations.
- Avoid fixed iPhone-only layouts.

### macOS

- Use `NavigationSplitView` for sidebars and detail views.
- Use `Table` for tabular data when suitable.
- Use toolbars, menus, inspectors, and commands in platform-appropriate ways.
- Avoid translating touch-first iOS layouts directly to macOS without adaptation.

## Figma organism naming

Use:

```text
Organisms / Settings Form
Organisms / Sidebar
Organisms / Inspector Panel
Organisms / Detail Panel
Organisms / Content List
Organisms / Profile Header
Organisms / Toolbar
```

Avoid:

```text
Organisms / Big Card Section
Organisms / Desktop Left Column
Organisms / Blue Header Area
```

## Code Connect guidance

For native containers, Code Connect snippets should emit the native structure.

Prefer:

```swift
Form {
    Section("Account") {
        TextField("Name", text: $name)
    }
}
```

Prefer:

```swift
NavigationSplitView {
    SidebarView(selection: $selection)
} detail: {
    DetailView(selection: selection)
}
```

Avoid custom organisms that reimplement `Form`, `List`, `Table`, or split-view behavior without reason.

## Review checklist

- Organisms compose atoms and molecules.
- Native containers are used for standard patterns.
- iOS, iPadOS, and macOS differences are handled deliberately.
- Figma slots are used for flexible content areas.
- Code Connect snippets show the intended SwiftUI structure.
- Custom organisms have clear composition or behavior value.


## Accuracy Template

When producing structured output, use `template.md` in this skill directory as the response pattern. Adapt the template to the user's specific task and omit irrelevant sections.
