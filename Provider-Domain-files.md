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



## The `SignatureInformation` item
The `signatures` structure stores the documentation on what the arguments of a function are. Let’s again take an excerpt from the `buffer.ts` file, this time looking at the signature for `buffer.make()`.
```ts
export const signatures: Array<SignatureInformation> = [
    {
        documentation: undefined,
        label: 'buffer.make(bufferSize[, style])',
        parameters: [
            {
                documentation: 'The maximum number of readings that can be stored in bufferVar; minimum is 10.',
                label: 'bufferSize',
            },
            {
                documentation: 'The type of reading buffer to create as some buffer.STYLE_*. Defaults to \
buffer.STYLE_STANDARD.\n\
Once the first reading is stored in a COMPACT buffer, its range, display digits, and units cannot be changed.\n\
WRITABLE buffers are used to import external data and cannot be used to collect readings from the instrument.',
                label: 'style',
            },
        ],
    },
]
```
This time, there is no boilerplate section and each block relates directly to a command or function. The first `label` key identifies which command these parameters are for. In the `parameters` array, the arguments of a function are listed one-by-one with `documentation` and `label` keys.  

#### Functions with multiple correct argument arrangements
Some functions have multiple arrangements of their arguments that are all correct. To see what to do in these cases, let’s look at the `buffer.write.reading()` command:
```ts
   {
        data: {
            parameterTypes: new Map(),
            qualifier: 0
        },
        documentation: undefined,
        label: 'buffer.write.reading(bufferVar, readingValue[, seconds][, fractionalSeconds][, status])',
        parameters: [
            {
                documentation: 'The name of the buffer.',
                label: 'bufferVar',
            },
            {
                documentation: 'The first value that is recorded in the buffer index.',
                label: 'readingValue',
            },
            {
                documentation: 'An integer that repesents the seconds.',
                label: 'seconds',
            },
            {
                documentation: 'The portion of the time that represents the fractional seconds.',
                label: 'fractionalSeconds',
            },
            {
                documentation: 'The reading that is the start of a group of readings: buffer.STAT_START_GROUP; set to \
256 to graph a family of curves (default is 0).',
                label: 'status',
            },
        ],
    },
    {
        data: {
            parameterTypes: new Map(),
            qualifier: 1
        },
        documentation: undefined,
        label: 'buffer.write.reading(bufferVar, readingValue[, extraValue][, seconds][, fractionalSeconds][, status])',
        parameters: [
            {
                documentation: 'The name of the buffer.',
                label: 'bufferVar',
            },
            {
                documentation: 'The first value that is recorded in the buffer index.',
                label: 'readingValue',
            },
            {
                documentation: 'A second value that is recorded in the buffer index (only valid for buffer style \
WRITABLE_FULL).',
                label: 'extraValue',
            },
            {
                documentation: 'An integer that repesents the seconds.',
                label: 'seconds',
            },
            {
                documentation: 'The portion of the time that represents the fractional seconds.',
                label: 'fractionalSeconds',
            },
            {
                documentation: 'The reading that is the start of a group of readings: buffer.STAT_START_GROUP; set to \
256 to graph a family of curves (default is 0).',
                label: 'status',
            },
        ],
    },
```
Notice the two correct ways to write the command are: `buffer.write.reading(bufferVar, readingValue[, seconds][, fractionalSeconds][, status])` and `buffer.write.reading(bufferVar, readingValue[, extraValue][, seconds][, fractionalSeconds][, status])`.  To identify that these are separate valid signatures for the same function, a data key is added before each:
```ts
        data: {
            parameterTypes: new Map(),
            qualifier: 1
        },
```
The `qualifier` is a zero indexed number unique for each version of the function signature.  Other than this data key, each version of the function signature is treated like any other function.