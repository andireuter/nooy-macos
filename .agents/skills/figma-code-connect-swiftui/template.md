# Accuracy Template

Use this file when applying the skill to produce consistent, reviewable results. Fill the sections that are relevant to the user's task and omit sections that do not apply.


## Task Intake

- Figma component URL:
- SwiftUI target component:
- Target platform(s): iOS / iPadOS / macOS
- Figma properties:
- Required generated snippet:
- Existing custom SwiftUI type, if any:

## Code Connect Template Structure

```ts
// url=<Figma component URL>
// component=<SwiftUI native component or project component>

import figma from 'figma'

const instance = figma.selectedInstance

export default {
  example: figma.code`
// SwiftUI snippet here
`,
  imports: ['import SwiftUI'],
  id: '<stable-id>',
}
```

## Mapping Table

| Figma property | Code Connect read | SwiftUI output |
|---|---|---|
| Title | `instance.getString('Title')` | `Button("...")` / `Text("...")` |
| Disabled | `instance.getBoolean('Disabled')` | `.disabled(true)` |
| Variant | `instance.getEnum(...)` | `.buttonStyle(...)` |
| Content | `instance.getSlot('Content')` | `@ViewBuilder`/nested snippet |

## Output Format

```text
Suggested file: CodeConnect/<Component>.figma.ts
Purpose: <component mapping>
Generated SwiftUI: <native component first>
```

Then provide the `.figma.ts` file content.

## Accuracy Checklist

- The `.figma.ts` file is TypeScript, but the generated snippet is SwiftUI.
- Include `import SwiftUI` in `imports`.
- Prefer native SwiftUI components over custom views.
- Do not invent custom SwiftUI types unless Code Connect explicitly maps to an existing type.
- Keep stable unique `id` values.
- Add platform notes when iOS/iPadOS/macOS snippets differ.
