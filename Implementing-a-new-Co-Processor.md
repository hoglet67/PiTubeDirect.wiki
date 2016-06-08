This tutorial should guide you through adding a new Co Processor to PiTubeDirect.

It uses the task of adding a Z80 Co Processor as a concrete example.

First, created a header file for the new Co Processor, with a single method, named copro_xxx_emulator()

**src/copro-z80.h**
```
// copro-z80.h
#ifndef COPRO_Z80_H
#define COPRO_Z80_H

extern void copro_z80_emulator();

#endif
```
Next, create a skeleton implementation of this method:

**src/copro-z80.c**
```
TODO
```
Now decide what co processor number(s) you want to assign to the new coprocessor. If possible, be consistent with the numbering used by the [Matchbox Co Processor](https://github.com/hoglet67/CoPro6502/wiki#dip-switch-settings). In the case of the Z80, numbers 4-7 will be used. Multiple numbers might be used, for example, to select different emulation speeds.

The new co processor can now be added into the top-level application.

Three changes need to be made:

1) Add a #include for the header file:

**src/tube-client.c**
```
#include "copro-lib6502.h"
#include "copro-65tube.h"
#include "copro-80186.h"
#include "copro-arm2.h"
#include "copro-32016.h"
#include "copro-null.h"
#include "copro-z80.h"   // New emulator
```
2) Edit the emulator_names[] array to make sure the elements that correspond to your new Co Processor are correctly named:

**src/tube-client.c**
```
static const char * emulator_names[] = {
   "65C02 (65tube)",
   "65C02 (65tube)",
   "65C02 (lib6502)",
   "65C02 (lib6502)",
   "Z80",               // updated entry 4
   "Z80",               // updated entry 5
   "Z80",               // updated entry 6
   "Z80",               // updated entry 7
   "80286",
   "6809",
   "68000",
   "PDP11",
   "ARM2",
   "32016",
   "Null/SPI",
   "BIST"
};
```
3) And to the same for the emulator_functions[] array:

**src/tube-client.c**
```
static const func_ptr emulator_functions[] = {
   copro_65tube_emulator,
   copro_lib6502_emulator,
   copro_65tube_emulator,
   copro_lib6502_emulator,
   copro_z80_emulator,  // updated entry 4
   copro_z80_emulator,  // updated entry 5
   copro_z80_emulator,  // updated entry 6
   copro_z80_emulator,  // updated entry 7
   copro_80186_emulator,
   copro_null_emulator,
   copro_null_emulator,
   copro_null_emulator,
   copro_arm2_emulator,
   copro_32016_emulator,
   copro_null_emulator,
   copro_null_emulator
};
```
Edit the add_executable() section of the CMakeLists.txt file to include the new files:

**src/CMakeLists.txt**
```
#    Z80
     copro-z80.h
     copro-z80.c
```

     