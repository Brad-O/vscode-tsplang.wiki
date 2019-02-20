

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