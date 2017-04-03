**Known Issues in [Boa Release](https://github.com/hoglet67/PiTubeDirect/releases/tag/boa) (2017-03-03):**
- see https://github.com/hoglet67/PiTubeDirect/issues
- see also fixes in next release, below

**Draft release notes for next release, Cobra:**
- Features:
  * improved performance for most cores.
  * configurable memory size for 32016 core.
  * debugger available for most cores, supporting watchpoints, breakpoints, disassembly, using command line over a serial connection. (Needs a wiki page? See [here](http://stardot.org.uk/forums/viewtopic.php?p=163541#p163541) for now.)
- Fixes:
  * improved convergence of PiTubeDirect code with B-em emulator code.
  * coding correctness improvements.
  * some dead code removed.

**Ideas for Future Work:**
- Add the GCC version to the REM statements in the Sphere demo
- Faster booting ideas:
  * Move to GCC 6.x for smaller kernels (currently issue with Pi 3 code generation)
  * Reduce size of BSS region
  * Investigate why currently Pi 2/3 much slower to start
- Get LED working on more models (Pi 2/3 might be hard)
- Update Pi One kernel to detect model and adjust GPIO dynamically
- Interrupt driven serial output driver
- Implement new PDP-11 Co Processor
- Faster Z80 Co Processor

**Diamond Back Release (preliminary, will promote these to issues):**
- TODO