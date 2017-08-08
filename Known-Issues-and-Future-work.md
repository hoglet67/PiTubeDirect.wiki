**Known Issues in [Cobra Release](https://github.com/hoglet67/PiTubeDirect/releases/tag/cobra) (2017-06-07):**
- see https://github.com/hoglet67/PiTubeDirect/issues
- see also fixes in next release, below

**Draft release notes for next release, Diamondback:**
- Features:
   * Updated 6809 Client ROM to 1.02e
   * Implemented elk_mode configuration property (enables patching of 6502 code in Client ROMs for Elk Tube address)

- Fixes:
   * Fixed a GPU issue that might result in lost read messages if there is a glitch in a0
   * Fixed a GPU issue that delayed the tube cycle following a nTube glitch causing random failures
   * Fixed an issue with Mini UART initialisation than sometimes meant receiving didn't work
   * Build script tidy-ups

**Ideas for Future Work:**
- Add the GCC version to the REM statements in the Sphere demo
- Get LED working on more models (Pi 2/3 might be hard)
- Implement new PDP-11 Co Processor
- Faster Z80 Co Processor

**Egg Eater Release (preliminary, will promote these to issues):**
- TODO