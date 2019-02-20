Each `domain.ts` file requires a header after the License statement in the form:
```ts
'use strict'

import { CompletionItemKind, MarkupKind } from 'vscode-languageserver'
import { InstrumentSpec } from '..'
import { CompletionItem, SignatureInformation } from '../../decorators'
```
The command information is then stored in three different structures in the file: `completionDocs`, `completions` and `signatures`.

## The `completionDocs` item
This item is used to store documentation that needs to reference an instruments specifications.
```ts
export const completionDocs: Map<string, MarkupContentCallback> = new Map([
    [
        'domain.command',
        (spec: InstrumentSpec): MarkupContent => MarkupContent`\
\`\`\`lua\ndomain.command\n\`\`\`\n\
\n\
Documentation.
\n\
A spec range: ${spec.item.table[0]} to ${spec.item.table[spec.item.table.length - 1]}\
A spec number: ${spec.item.name}\
`
    ],
])
```
## The `CompletionItem` item
### For Functions:
Functions are commands that that take an input. They may or may not return an output.
```ts
export const completions: Array<CompletionItem> = [
    {
        kind: CompletionItemKind.Module,
        label: 'domain'
    },
    {
        data: { domains: ['domain'] },
        documentation: {
            kind: MarkupKind.Markdown,
            value: '```lua\nfunction command(parameter)\n```\n\
\n\
domain.command(parameter)\n\
\n\
Description'
        },
        kind: CompletionItemKind.Function,
        label: 'command'
    },
]
```
### For Properties (Attributes):
Properties are values that may be set and/or retrieved as a variable in Lua. They appear in most instrument reference manuals as "Attributes" with a "(R)" after for read-only, or a "(RW)" for read-write.
```ts
export const completions: Array<CompletionItem> = [
    {
        kind: CompletionItemKind.Module,
        label: 'domain'
    },
    {
        data: { domains: ['domain'] },
        documentation: {
            kind: MarkupKind.Markdown,
            value: '```lua\ndomain.command(parameter)\n```\n\
\n\
Description'
        },
        kind: CompletionItemKind.Property,
        label: 'command'
    },
]
```

## The `SignatureInformation` item
```ts
export const signatures: Array<SignatureInformation> = [
    {
        documentation: undefined,
        label: 'domain.command(parameter)',
        parameters: [
            {
                documentation: 'description of parameter',
                label: 'parameter',
            },
        ],
    },
]
```
Or, if Markdown is required in the parameter documentation, use:
```ts
    {
        documentation: undefined,
        label: 'domain.command(parameter)',
        parameters: [
            {
                documentation: {
                    kind: MarkupKind.Markdown,
                    value: 'description of parameter',
                },
                label: 'parameter',
            },
        ],
    },
```

