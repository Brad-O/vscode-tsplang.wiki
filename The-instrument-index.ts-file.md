# All about an instrument’s index.ts file

All the information on what commands an instrument uses are stored in a typescript file, `index.ts`, at: `\server\src\instrument\modelNumber\index.ts`.  Where `modelNumber` is the model number of a particular instrument.

## Purpose
The purpose of each instrument's `index.ts` file is to reference the `command.ts` files at `\server\src\instrument\provider\`.  In this way, there is one central pool of commands and each instrument pulls the commands that it uses from the pool. This file also stores which arguments of a command are limited to an enumerator, for example `buffer.make()` takes a buffer style as it’s second argument which must a style from `buffer.STYLE_*`.

