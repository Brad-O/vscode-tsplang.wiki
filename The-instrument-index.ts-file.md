# All about an instrument’s index.ts file

All the information on what commands an instrument uses are stored in a typescript file, index.ts, at: `\server\src\instrument\`_`modelNumber`_`\index.ts`.  Where _modelNumber_ is the model number of a particular instrument.

## Purpose
The purpose of each instrument's index.ts file is to reference the commands at `\server\src\instrument\provider\`.  In this way, there is one central pool of commands and each instrument pulls the commands that it uses from the pool.  

## Header
All instrument index.ts files must use the following header after the license statement:
```
'use strict'

import { ApiSpec, ExclusiveCompletionApiSpec, InstrumentSpec } from '..'
```

## Commands and functions
