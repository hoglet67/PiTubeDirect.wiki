**Known Issues in [Boa Release](https://github.com/hoglet67/PiTubeDirect/releases/tag/boa) (2017-03-03):**
- see https://github.com/hoglet67/PiTubeDirect/issues
- see also fixes in next release, below

**Draft release notes for next release, Cobra:**
- Features:
  * improved performance for most cores.
  * faster booting; more likely to have the copro detected at cold power on.
  * better Pi model detection simplifies build process.
  * configurable memory size for 32016 core (see [here](https://github.com/hoglet67/PiTubeDirect/wiki/Examples-for-each-CoPro-core#the-natsemi-32016-core))
  * debugger available for most cores, supporting watchpoints, breakpoints, disassembly, using command line over a serial connection. (Needs a wiki page? See [here](http://stardot.org.uk/forums/viewtopic.php?p=163541#p163541) for now.)
  * toolchain is now [GCC v6](https://github.com/hoglet67/PiTubeDirect/wiki/Build-dependencies#linux)
- Fixes:
  * improved convergence of PiTubeDirect code with B-em emulator code.
  * coding correctness improvements.
  * some dead code removed.
- Experimental:
  * configurable bus timing to explore worst-case installations (Beebs with lots of expansions)

**Ideas for Future Work:**
- Add the GCC version to the REM statements in the Sphere demo
- Get LED working on more models (Pi 2/3 might be hard)
- Implement new PDP-11 Co Processor
- Faster Z80 Co Processor

**Diamond Back Release (preliminary, will promote these to issues):**
- TODO