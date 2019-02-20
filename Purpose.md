# The Provider `domain.ts` files
All information about what a command or namespace does is stored in .ts files at `\server\src\instrument\provider\domain.ts`.  where `domain` is the namespace where specific commands are stored, e.g. `buffer` or `smu`.  

## Purpose
This information is stored in provider so that each instrument can pull only the commands and namespaces it uses from a central location (via the `instrument.ts` file). `domain.ts` files store the autocomplete pop-up text for commands as well as information on which arguments of a function are limited to an enumerator i.e. when defining a buffer style, you’re limited to describing it with `buffer.STYLE_*` enumerations.  The information on the enumerators are stored in a separate file at `domain-enum.ts`.  

# The Provider `domain-enum.ts` files
Each command namespace needs a separate `domain.ts` file as well as `domain-enum.ts` file if the namespace includes enumerators.  For example: `smu-enums.ts` is a separate file to store the enumerators for the `smu` namespace. i.e. `smu.ON`, `smu.OFFMODE_HIGHZ`, etc.

# The Provider `domain1-domain2.ts` files
A provider file can only provide one "level" of namespace at a time. This may seem like a disadvantage but it greatly helps with segmenting commands. For example: `smu.ts` is a different file from `smu-source.ts` because there exist commands in the form `smu.command` as well as `smu.source.command`.  Each file represents a different namespace.

# The instrument `index.ts` files

All the information on what commands and enumerations an instrument uses are stored in a typescript file, `index.ts`, at: `\server\src\instrument\modelNumber\index.ts`.  Where `modelNumber` is the model number of a particular instrument.

## Purpose
The purpose of each instrument's `index.ts` file is to reference the `domain.ts` files at `\server\src\instrument\provider\`.  In this way, there is one central pool of commands and each instrument pulls the commands that it uses from the pool. This file also stores which arguments of a command are limited to an enumerator, for example `buffer.make()` takes a buffer style as its second argument which must a style from `buffer.STYLE_*`.