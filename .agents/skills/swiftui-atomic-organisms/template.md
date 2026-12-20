# Accuracy Template

Use this file when applying the skill to produce consistent, reviewable results. Fill the sections that are relevant to the user's task and omit sections that do not apply.


## Task Intake

- Organism name:
- Target platform(s): iOS / iPadOS / macOS
- Feature area:
- Molecules/atoms included:
- Data dependencies:
- Navigation/presentation responsibilities:

## Organism Planning Table

| Section | Composed elements | Data source | Actions | Platform notes |
|---|---|---|---|---|
| `<section>` | `<molecules/atoms>` | `<state/model>` | `<closures>` | `<iOS/iPadOS/macOS>` |

## Preferred Containers

- Use `Form` and `Section` for settings/data entry.
- Use `List` for collections.
- Use `NavigationSplitView` for sidebar/detail patterns on iPadOS and macOS.
- Use `ToolbarItem` for platform toolbar actions.

## Output Format

```text
Organism: <Name>
Purpose: <one sentence>
Composes: <atoms/molecules>
State ownership: <owned/injected/view model>
Navigation ownership: <none/links/presentation>
Recommended SwiftUI container: <Form/List/VStack/NavigationSplitView/etc.>
```

## Accuracy Checklist

- Do not move page-specific business logic into an organism.
- Keep dependencies injected where possible.
- Prefer native containers and system presentations.
- Call out when iOS, iPadOS, and macOS need different navigation structure.
