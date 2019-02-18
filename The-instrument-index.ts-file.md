# All about an instrument’s index.ts file

All the information on what commands an instrument uses are stored in a typescript file, `index.ts`, at: `\server\src\instrument\modelNumber\index.ts`.  Where `modelNumber` is the model number of a particular instrument.

## Purpose
The purpose of each instrument's `index.ts` file is to reference the `command.ts` files at `\server\src\instrument\provider\`.  In this way, there is one central pool of commands and each instrument pulls the commands that it uses from the pool. This file also stores which arguments of a command are limited to an enumerator, for example `buffer.make()` takes a buffer style as it’s second argument which must a style from `buffer.STYLE_*`.

## Header
All instrument index.ts files must use the following header after the license statement:
```
'use strict'

import { ApiSpec, ExclusiveCompletionApiSpec, InstrumentSpec } from '..'
```

## Structure
The information on which commands an instrument uses are stored as constants of the type `ApiSpec`, the structure of the `index.ts` file is to provide these constants. 

### Top level commands
Let’s look at the most basic command, `beeper.beep`:
```ts
const beeper: ApiSpec = {
    children: [
        { label: 'beeper.beep' },
    ],
    label: 'beeper'
}
```
Notice that we are creating an `ApiSpec` constants with the name `beeper`, we then list the children of `beeper` with the `label` key, being `beeper.beep`.  Children must be a final function or command, they cannot be another namespace. Most commands and functions are not a the top level namespace through, for example `smu.source.range` exists in the `smu.source` namespace

### Namespaces
Let’s look at the `buffer` namespace for a more complex example.

#### Enumerations
Many TSP commands utilize enumerations when there are limited values allowed or when one argument needs to represent something complex. The buffer namespace has several enumerations, let’s look at a subset and pretend the namespace _only_ has an enumerator for the style of a buffer:
```ts
namespace Buffer {
    const bufferEnumStyle: Array<ExclusiveCompletionApiSpec> = [
        { label: 'buffer.STYLE_COMPACT' },
        { label: 'buffer.STYLE_FULL' },
        { label: 'buffer.STYLE_STANDARD' },
        { label: 'buffer.STYLE_WRITABLE' },
        { label: 'buffer.STYLE_WRITABLE_FULL' },
    ]
}
```
Notice that we declared `Buffer` as a `namespace` since there are (or will be) multiple commands, functions, and enumerations associated with the `buffer` namespace. 

Enumerations are of the data type `ExclusiveCompletionApiSpec` and the `label` keys list all the possible options for that enumeration. The code block above though has only _declared_ the `bufferEnumStyle` enumeration though, it won’t be utilized until we `export` the enumeration through the namespace as shown below.

#### Commands
Now let’s look at how commands are shown by looking at a subset of the `buffer` namespace. Pretend that the `bufferEnumStyle` code we just covered is included, though it’s omitted below.
```ts
namespace Buffer {
   // Section for bufferEnumStyle described above.
   export const buffer: ApiSpec = {
        children: [
            { label: 'buffer.clearstats' },
            {
                label: 'buffer.make',
                signatureExclusives: [
                    {
                        parameters: new Map([
                            [ 1, bufferEnumStyle ],
                        ]),
                    }
                ]
            },
        ],
        enums: [
            ...bufferEnumStyle,
        ],
        label: 'buffer'
    }
}
```
Here we’re saying which commands in the `buffer` namespace are used by this instrument. In this case, only `buffer.clearstats` and `buffer.make`.  They are listed as `children` of the constant `buffer` which is of the ApiSpec data type. First, the `label` key shows that `buffer.clearstats` is needed.  Then, we see that same `label` key show `buffer.make` is needed.  

`buffer.make` also includes the `signatureExclusives` key to show that at least one of its arguments takes an enumeration as an argument. The `parameters` key describes the exact limitations with a zero indexed number representing which position the argument is in, and then the name of the enumerator that hold the options for the argument, in this case `bufferEnumStyle`.  You could repeat the `parameters` key for multiple exclusive arguments.  Looking at the documentation, the full syntax is `buffer.make(size, bufferStyle)`.

Finally, the enumerations we declared above are attached to the namespace with the `enums` key.  The namespace ends with a `label` key that will actually be seen by the user.  The `label` keys always contain the names that are seen by users, the names of variables (like `Buffer` being the name of the namespace) are only used in the backend.

## Footer
Each `index.ts` file ends with two final functions: `getApiSpec()` and `getInstrumentSpec()`.  Each namespace must be listed in the return of `getApiSpec()` to be used by the extension.  