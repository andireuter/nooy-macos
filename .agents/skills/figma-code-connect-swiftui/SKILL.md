---
name: figma-code-connect-swiftui
description: Use this skill when creating, reviewing, or improving Figma Code Connect mappings for SwiftUI projects across iOS, iPadOS, and macOS. Apply it when writing `.figma.ts` template files that emit SwiftUI snippets, mapping Figma Apple platform components to native SwiftUI controls, or helping Codex use Figma MCP context without creating unnecessary custom SwiftUI components.
---

# Figma Code Connect for SwiftUI

## Goal

Create Figma Code Connect templates that generate native SwiftUI snippets across iOS, iPadOS, and macOS.

The template file may be TypeScript, but the generated code snippet should be SwiftUI.

## Core rule

Use Code Connect to make the intended SwiftUI implementation explicit.

Prefer snippets that use native SwiftUI components.

Avoid snippets that invent custom SwiftUI components unless the project explicitly requires them.

## Preferred format

Prefer `.figma.ts` template files.

Suggested locations:

```text
CodeConnect/Button.figma.ts
CodeConnect/TextField.figma.ts
CodeConnect/Toggle.figma.ts
CodeConnect/Picker.figma.ts
CodeConnect/Form.figma.ts
CodeConnect/List.figma.ts
CodeConnect/Table.figma.ts
CodeConnect/NavigationStack.figma.ts
CodeConnect/NavigationSplitView.figma.ts
CodeConnect/Toolbar.figma.ts
```

## Template file pattern

Every template should:

1. Start with a Figma `url` metadata comment.
2. Optionally include `source` and `component` metadata comments.
3. Import `figma` from `figma`.
4. Read properties from `figma.selectedInstance`.
5. Map Figma variants to SwiftUI values.
6. Export `example`, `imports`, and `id`.

## Example: Button

```ts
// url=https://www.figma.com/file/FILE_ID/Button?node-id=NODE_ID
// component=SwiftUI.Button

import figma from 'figma'

const instance = figma.selectedInstance

const title = instance.getString('Title')
const disabled = instance.getBoolean('Disabled')

const style = instance.getEnum('Variant', {
  Prominent: '.borderedProminent',
  Bordered: '.bordered',
  Plain: '.plain',
})

const controlSize = instance.getEnum('Size', {
  Mini: '.mini',
  Small: '.small',
  Regular: '.regular',
  Large: '.large',
})

const role = instance.getEnum('Role', {
  Normal: 'nil',
  Destructive: '.destructive',
  Cancel: '.cancel',
})

export default {
  example: figma.code`
Button("${title}", role: ${role}) {
    // TODO: action
}
.buttonStyle(${style})
.controlSize(${controlSize})
${disabled ? figma.code`.disabled(true)` : null}
`,
  imports: ['import SwiftUI'],
  id: 'swiftui-button',
}
```

Expected SwiftUI output:

```swift
Button("Continue", role: nil) {
    // TODO: action
}
.buttonStyle(.borderedProminent)
.controlSize(.regular)
```

## Example: Text Field

```ts
// url=https://www.figma.com/file/FILE_ID/TextField?node-id=NODE_ID
// component=SwiftUI.TextField

import figma from 'figma'

const instance = figma.selectedInstance

const label = instance.getString('Label')
const inputType = instance.getEnum('Input Type', {
  Text: 'text',
  Email: 'email',
  Number: 'number',
  Search: 'search',
})
const disabled = instance.getBoolean('Disabled')

const keyboardModifier =
  inputType === 'email'
    ? figma.code`.textContentType(.emailAddress)`
    : inputType === 'number'
      ? figma.code`.textContentType(.oneTimeCode)`
      : inputType === 'search'
        ? figma.code`.textContentType(.none)`
        : null

export default {
  example: figma.code`
TextField("${label}", text: $text)
${keyboardModifier}
${disabled ? figma.code`.disabled(true)` : null}
`,
  imports: ['import SwiftUI'],
  id: 'swiftui-text-field',
}
```

## Example: Toggle

```ts
// url=https://www.figma.com/file/FILE_ID/Toggle?node-id=NODE_ID
// component=SwiftUI.Toggle

import figma from 'figma'

const instance = figma.selectedInstance

const title = instance.getString('Title')
const subtitle = instance.getString('Subtitle')
const disabled = instance.getBoolean('Disabled')

const label = subtitle
  ? figma.code`
VStack(alignment: .leading) {
    Text("${title}")
    Text("${subtitle}")
        .font(.footnote)
        .foregroundStyle(.secondary)
}
`
  : figma.code`Text("${title}")`

export default {
  example: figma.code`
Toggle(isOn: $isOn) {
    ${label}
}
${disabled ? figma.code`.disabled(true)` : null}
`,
  imports: ['import SwiftUI'],
  id: 'swiftui-toggle',
}
```

## Example: Picker

```ts
// url=https://www.figma.com/file/FILE_ID/Picker?node-id=NODE_ID
// component=SwiftUI.Picker

import figma from 'figma'

const instance = figma.selectedInstance

const title = instance.getString('Title')
const style = instance.getEnum('Style', {
  Menu: '.menu',
  Segmented: '.segmented',
  Wheel: '.wheel',
})

export default {
  example: figma.code`
Picker("${title}", selection: $selection) {
    Text("First").tag(Selection.first)
    Text("Second").tag(Selection.second)
}
.pickerStyle(${style})
`,
  imports: ['import SwiftUI'],
  id: 'swiftui-picker',
}
```

## Example: Form

```ts
// url=https://www.figma.com/file/FILE_ID/Form?node-id=NODE_ID
// component=SwiftUI.Form

import figma from 'figma'

const instance = figma.selectedInstance
const content = instance.getSlot('Content')

export default {
  example: figma.code`
Form {
    ${content}
}
`,
  imports: ['import SwiftUI'],
  id: 'swiftui-form',
}
```

## Example: List

```ts
// url=https://www.figma.com/file/FILE_ID/List?node-id=NODE_ID
// component=SwiftUI.List

import figma from 'figma'

const instance = figma.selectedInstance
const row = instance.getSlot('Row')

export default {
  example: figma.code`
List(items) { item in
    ${row}
}
`,
  imports: ['import SwiftUI'],
  id: 'swiftui-list',
}
```

## Example: macOS Table

```ts
// url=https://www.figma.com/file/FILE_ID/Table?node-id=NODE_ID
// component=SwiftUI.Table

import figma from 'figma'

const instance = figma.selectedInstance
const title = instance.getString('Title')

export default {
  example: figma.code`
Table(items) {
    TableColumn("${title}") { item in
        Text(item.title)
    }
}
`,
  imports: ['import SwiftUI'],
  id: 'swiftui-table',
}
```

## Example: Navigation Split View

```ts
// url=https://www.figma.com/file/FILE_ID/NavigationSplitView?node-id=NODE_ID
// component=SwiftUI.NavigationSplitView

import figma from 'figma'

const instance = figma.selectedInstance
const sidebar = instance.getSlot('Sidebar')
const detail = instance.getSlot('Detail')

export default {
  example: figma.code`
NavigationSplitView {
    ${sidebar}
} detail: {
    ${detail}
}
`,
  imports: ['import SwiftUI'],
  id: 'swiftui-navigation-split-view',
}
```

## Mapping table

| Figma component | Code Connect snippet should emit |
|---|---|
| Button | `Button` |
| Text Field | `TextField` |
| Secure Field | `SecureField` |
| Toggle | `Toggle` |
| Picker | `Picker` |
| Segmented Picker | `Picker` + `.pickerStyle(.segmented)` |
| Symbol | `Image(systemName:)` |
| Label | `Label` |
| Progress | `ProgressView` |
| List | `List` |
| Table | `Table` on macOS when appropriate |
| Form | `Form` |
| Section | `Section` |
| Navigation Stack | `NavigationStack` |
| Navigation Split View | `NavigationSplitView` |
| Toolbar | `.toolbar` + `ToolbarItem` |
| Sheet | `.sheet` |
| Popover | `.popover` |
| Alert | `.alert` |
| Confirmation Dialog | `.confirmationDialog` |

## Avoid

Avoid Code Connect snippets like:

```swift
PrimaryButton(title: "Continue")
CustomTextField(text: $text)
ToggleRow(title: "Notifications", isOn: $isOn)
CustomAlert(...)
```

unless these components already exist in the SwiftUI project and are intentionally part of the design system.

## MCP instructions

For the SwiftUI component library, add this instruction:

```text
Use the Code Connect snippet as the source of truth. Prefer native SwiftUI controls across iOS, iPadOS, and macOS over custom components. Only create custom SwiftUI views when native controls and modifiers cannot express the design or when Code Connect explicitly maps to an existing custom component.
```

For macOS components:

```text
Preserve macOS platform conventions such as sidebars, tables, toolbars, menus, keyboard navigation, pointer interaction, popovers, and inspector-style layouts where appropriate.
```

## Review checklist

- Generated snippet is SwiftUI.
- `import SwiftUI` is included.
- Snippet uses a native control where possible.
- Figma properties map to SwiftUI parameters or modifiers.
- Disabled, role, size, style, platform, and accessibility are preserved when relevant.
- iOS, iPadOS, and macOS patterns are represented explicitly.
- Template does not invent custom components.
- Template has a stable unique `id`.
- Snippet is useful for Codex through Figma MCP.


## Accuracy Template

When producing structured output, use `template.md` in this skill directory as the response pattern. Adapt the template to the user's specific task and omit irrelevant sections.
