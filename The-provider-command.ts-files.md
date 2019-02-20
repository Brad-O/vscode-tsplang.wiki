# All about the provider’s command.ts files
All information about what a command or namespace does is stored in .ts files at `\server\src\instrument\provider\command.ts`.  where `command` is the name of the specific command, e.g. `buffer` or `smu`.  

## Purpose
This information is stored in provider so that each instrument can pull only the commands it uses from a central location (via the `instrument.ts` file). `command.ts` files store the autocomplete pop-up text for commands as well as information on which arguments of a function are limited to an enumerator i.e. when defining a buffer style, you’re limited to describing it with `buffer.STYLE_*` enumerations.  The information on the enumerators are stored in a separate file at `command-enum.ts`.  

## Variety
Each command namespace needs a separate `command.ts` file as well as `command-enum.ts` file if the namespace includes enumerators.  For example:
* `smu.ts` is a different file from `smu-source.ts` because there exist commands in the form `smu.command` as well as `smu.source.command`.  Each file represents a different namespace.
* `smu-enums.ts` is a separate file to store the enumerators for the `smu` namespace. i.e. `smu.ON`, `smu.OFFMODE_HIGHZ`, etc.

