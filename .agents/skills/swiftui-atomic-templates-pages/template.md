# Accuracy Template

Use this file when applying the skill to produce consistent, reviewable results. Fill the sections that are relevant to the user's task and omit sections that do not apply.


## Task Intake

- Screen/page name:
- Target platform(s): iOS / iPadOS / macOS
- Route/navigation context:
- Template candidate:
- Data and state source:

## Template vs Page Decision

| Question | Template | Page |
|---|---|---|
| Reusable layout without concrete data? | Yes | No |
| Owns feature state or navigation? | No | Yes |
| Bound to a route/window/screen? | Usually no | Yes |

## Output Template

```text
Template: <Name>
Purpose: reusable layout structure
Slots: <header/sidebar/content/footer/etc.>
Recommended containers: <NavigationStack/NavigationSplitView/TabView/etc.>

Page: <Name>
Purpose: concrete screen
State: <view model/bindings/query>
Actions: <navigation/presentation/domain actions>
```

## SwiftUI Skeleton

```swift
struct <TemplateName><Content: View>: View {
    @ViewBuilder var content: Content

    var body: some View {
        content
    }
}
```

## Accuracy Checklist

- Use templates for layout reuse, not business behavior.
- Use pages for data loading, view models, navigation, and feature state.
- Prefer `NavigationSplitView` for iPadOS/macOS sidebar-detail layouts.
- Prefer `NavigationStack` for iPhone-style push navigation.
- Keep macOS window/toolbar conventions distinct from iOS tab/navigation conventions.
