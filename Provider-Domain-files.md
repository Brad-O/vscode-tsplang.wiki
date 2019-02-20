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



