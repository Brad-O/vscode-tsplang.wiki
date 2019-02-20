

## `command.ts` 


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