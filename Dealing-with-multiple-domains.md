# The `domain` parameter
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