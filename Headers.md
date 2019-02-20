This file lists the common import statements for most files and gives reasoning.

## All Files
All files must be accompanied by a license agreement at the very start of the file.  The license should be followed by:
```ts
'use strict'
```
This ((???))

## The instrument `index.ts` files
The instrument `index.ts` files should include a header like this:
```ts
import { ApiSpec, ExclusiveCompletionApiSpec, InstrumentSpec } from '..'
```
This imports the `ApiSpec`, `ExclusiveCompletionApiSpec`, and `InstrumentSpec` data types from the `/instrument/` directory.

## The provider `domain.ts` files
What the `domain.ts` files import is more variable. We’ll list all the possibilities and walk through when they’re needed.
```ts
import { CompletionItemKind, MarkupKind } from 'vscode-languageserver'
```
These two imports from `’vscode-languageserver’` are responsible for the documentation in the `completionItem` structure. You will almost always use both these imports. `CompletionItemKind` gives the options of defining whether a completion is a function, property, constant, etc. `MarkupKind` gives the completion the power to provide documentation in markup.
```ts
import { CompletionItem, MarkupContent, MarkupContentCallback, ParameterInformation, SignatureInformation } from '../../decorators'
```
`CompletionItem` and `SignatureInformation` provide their respective structures. So you will only need `SignatureInformation` if the domain contains functions that require signatures.  `ParameterInformation`, `MarkupContent`, and `MarkupContentCallback` are all used if you need to reference the instrument specifications in the documentation. You will also need:
```ts
import { DefaultFillValue, InstrumentSpec } from '..'
```
These imports allow referencing an instrument’s specifications by importing the `InstrumentSpec` object and the `DefaultFillValue` object.