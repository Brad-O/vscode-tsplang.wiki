# All about the provider’s _command_.ts files
All information about what a command or namespace does is stored in .ts files at `\server\src\instrument\provider\command.ts`.  where `command` is the name of the specific command, e.g. `buffer` or `smu`.  

## Purpose
This information is stored in provider so that each instrument can pull only the commands it uses from a central location (via the `instrument.ts` file). `command.ts` files store the autocomplete pop-up text for commands as well as information on which arguments of a function are limited to an enumerator i.e. when defining a buffer style, you’re limited to describing it with `buffer.STYLE_*` enumerations.  The information on the enumerators are stored in a separate file at `command-enum.ts`.  

## Variety
Each command namespace needs a separate `command.ts` file as well as `command-enum.ts` file if the namespace includes enumerators.  For example:
* `smu.ts` is a different file from `smu-source.ts` because there exist commands in the form `smu.command` as well as `smu.source.command`.  Each file represents a different namespace.
* `smu-enums.ts` is a separate file to store the enumerators for the `smu` namespace. i.e. `smu.ON`, `smu.OFFMODE_HIGHZ`, etc.

## Structure of `command.ts` files
Each `command.ts` file requires a header after the License statement in the form:
```ts
'use strict'

import { CompletionItemKind, MarkupKind } from 'vscode-languageserver'

import { CompletionItem, SignatureInformation } from '../../decorators'
```
The command information is then stored in two different structures in the file: `completions` and `signatures`.  These are the only two complete objects in the file and each part of the command has a place in both structures.  Let’s look at the `completions` structure first.  We’ll use an excerpt from `buffer.ts` as an example.
### The `completions` structure
```ts
export const completions: Array<CompletionItem> = [
    {
        kind: CompletionItemKind.Module,
        label: 'buffer'
    },
    {
        data: { domains: ['buffer'] },
        documentation: {
            kind: MarkupKind.Markdown,
            value: '```lua\nfunction clearstats(bufferVar)\n```\n\nbuffer.clearstats([bufferVar])\n\
\n\
Clear the statistical information associated with the specified buffer without clearing the readings.'
        },
        kind: CompletionItemKind.Function,
        label: 'clearstats'
    },
]
``` 
This structure stores the pop-up that appears while autocompleting the command. After declaring the structure with `export const completions: Array<CompletionItem>` the first block with `kind: CompletionItemKind.Module` identifies the structure as the autocomplete options for the `buffer` namespace. 

If you look at the `buffer-write.ts` file, you’ll notice that there is another key stored in this first part of the `completions` structure: `data: { domains: ['buffer'] }`, and the label key reads `write`.  This denotes that `write` exists as a sub-namespace of `buffer`.

The next part of the structure begins with `data: { domains: ['buffer'] }` and stores all the text that comes with the autocomplete pop-up. The `documentation` key is the most important here as that is what the user sees. It starts with a code block of the function syntax, identified as lua code so that it appears to user in the same way the actual tsp code will.  After the code block, the function syntax is repeated, this time in plain text with `[]` identifying which parameters are optional.  Finally descriptive text is provided, largely pulled from an instrument’s reference manual. It is appropriate to use this area to give any pertinent restrictions on using the function to the user.

This part of the structure ends with a `kind` key identifying the preceding keys as making up a function, and then the `label` key that is the name of the function as a user would type it.

The code in this second pair of brackets is repeated for each command or function in a namespace, changing `label` and `value` in `documentation` for each. You then have a complete `completions` structure.

### The `signatures` structure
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
