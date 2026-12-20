# Accuracy Template

Use this file when applying the skill to produce consistent, reviewable results. Fill the sections that are relevant to the user's task and omit sections that do not apply.


## Task Intake

- Target platform(s): iOS / iPadOS / macOS
- Design source: Figma link, screenshot, written spec, or existing SwiftUI code
- Atomic level requested: atoms / molecules / organisms / templates / pages / mixed
- Existing app conventions: note any naming, folder, module, or design-token conventions

## Classification Template

| UI element | Atomic level | SwiftUI/native component | Custom View needed? | Reason |
|---|---|---|---|---|
| `<element>` | `<atom/molecule/organism/template/page>` | `<Button/TextField/List/Form/etc.>` | `<yes/no>` | `<why>` |

## Implementation Plan

1. Identify semantic UI intent before naming components.
2. Prefer native SwiftUI controls for atom-level UI.
3. Promote to molecule only when multiple controls or labels form a reusable unit.
4. Promote to organism only when the section coordinates layout, state, or repeated composition.
5. Use templates for reusable screen structure and pages for concrete data/state.

## Output Format

```text
Atomic Design Summary
- Atoms: ...
- Molecules: ...
- Organisms: ...
- Templates: ...
- Pages: ...

Recommended SwiftUI Structure
- Sources/<Feature>/Atoms/...
- Sources/<Feature>/Molecules/...
- Sources/<Feature>/Organisms/...
- Sources/<Feature>/Templates/...
- Sources/<Feature>/Pages/...

Native SwiftUI Preservation Notes
- ...
```

## Accuracy Checklist

- Do not create custom SwiftUI atoms when a native control plus modifiers is enough.
- Keep atomic level names semantic, not visual.
- Mention platform differences explicitly when iOS, iPadOS, and macOS require different containers.
- Preserve accessibility, localization, Dynamic Type, keyboard navigation, and platform conventions.
