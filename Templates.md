# Using these templates
If `buffer.make(100)` then `domain.command(parameter)`

### `command.ts` completions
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

### `command.ts` signatures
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