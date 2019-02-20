# The Provider `domain.ts` files
All information about what a command or namespace does is stored in .ts files at `\server\src\instrument\provider\domain.ts`.  where `domain` is the namespace where specific commands are stored, e.g. `buffer` or `smu`.  

## Purpose
This information is stored in provider so that each instrument can pull only the commands and namespaces it uses from a central location (via the `instrument.ts` file). `domain.ts` files store the autocomplete pop-up text for commands as well as information on which arguments of a function are limited to an enumerator i.e. when defining a buffer style, you’re limited to describing it with `buffer.STYLE_*` enumerations.  The information on the enumerators are stored in a separate file at `domain-enum.ts`.  

## Items
### The `CompletionItem` item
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

# The Provider `domain-enum.ts` files
Each command namespace needs a separate `domain.ts` file as well as `domain-enum.ts` file if the namespace includes enumerators.  For example: `smu-enums.ts` is a separate file to store the enumerators for the `smu` namespace. i.e. `smu.ON`, `smu.OFFMODE_HIGHZ`, etc.

# The Provider `domain1-domain2.ts` files
A provider file can only provide one "level" of namespace at a time. This may seem like a disadvantage but it greatly helps with segmenting commands. For example: `smu.ts` is a different file from `smu-source.ts` because there exist commands in the form `smu.command` as well as `smu.source.command`.  Each file represents a different namespace.

# The instrument `index.ts` files

All the information on what commands and enumerations an instrument uses are stored in a typescript file, `index.ts`, at: `\server\src\instrument\modelNumber\index.ts`.  Where `modelNumber` is the model number of a particular instrument.

## Purpose
The purpose of each instrument's `index.ts` file is to reference the `domain.ts` files at `\server\src\instrument\provider\`.  In this way, there is one central pool of commands and each instrument pulls the commands that it uses from the pool. This file also stores which arguments of a command are limited to an enumerator, for example `buffer.make()` takes a buffer style as its second argument which must a style from `buffer.STYLE_*`.