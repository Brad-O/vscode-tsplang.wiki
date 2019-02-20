# Using these templates
If `buffer.make(100)` is a command, that generalizes to `domain.command(parameter)`

## The `domain`
The domain of an item is its encompassing namespace. Each item must have a trail of domains leading back to the global space, so there may be more than one domain.  If `smu.source.pulse.ilimit.level` is a command, you would generalize it to `domain1.domain2.domain3.domain4.command`. 

Domains are specified with the `data` property of objects. Looking at the CompletionItem object below, notice that where `domain:` appears, if the command is more than one domain deep, the domains are listed in reverse order, like so:
```ts
data: { domains: ['domain4', 'domain3', 'domain2', 'domain1'] },
```
You would add this `data` parameter to the first part of the CompletionItem object if the domain you’re specifying is not immediately descended from the global level.  For example, in the `smu.measure.ts` file, we see this at the start of the CompletionItem object:
```ts
    {
        data: { domains: ['smu'] },
        kind: CompletionItemKind.Module,
        label: 'measure'
    },
```

## `command.ts` 
### `CompletionItem` objects
#### For Functions:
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

## `command.ts` SignatureInformation objects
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

### `command-enum.ts` completions
```ts
export const completions: Array<CompletionItem> = [
    {
        data: { domains: ['domain'] },
        exclusive: true,
        kind: CompletionItemKind.EnumMember,
        label: 'ENUM'
    },
]
```