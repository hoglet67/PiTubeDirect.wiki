**Known Issues:**
- see https://github.com/hoglet67/PiTubeDirect/issues
- BAS135 crashes the Native ARM Co Pro on a Pi 3 (works on a Pi Zero)

**Future Work:**
- Add the GCC version to the REM metadata
- Faster booting: Move to GCC 6.x for smaller kernels (currently issue with Pi 3 code generation)
- Faster booting: Reduce size of BSS region
- Faster booting: Investigate why currently Pi 2/3 much slower to start
- Get LED to work on more models (Pi 2/3 might be hard)
- Update Pi One kernel to detect model and adjust GPIO dynamically
- Possible bug in 6809 Boot ROM with FLEX and pressing escape
- More work on Native ARM Co Pro (missing APIs)
- Interrupt driven serial output driver
- Implement new PDP-11 Co Processor
- Fix 80286 Co Processor Ctrl-break bug (Illegal opcode: 67 @ 0000:0DE2)
- Faster Z80 Co Processor
- Improve boot message from native ARM Co Pro
- Pass 6502 slow down factor in cmdtxt file / *fx 151,

**Boa Release (preliminary, will promote these to issues):**
- TODO

**Cobra Release (preliminary, will promote these to issues):**
- TODO

**Diamond Back Release (preliminary, will promote these to issues):**
- TODO

