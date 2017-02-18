**Known Issues in [Anaconda Release](http://stardot.org.uk/forums/viewtopic.php?p=158822#p158822) (2017-01-19):**
- see https://github.com/hoglet67/PiTubeDirect/issues
- see also fixes in next release, below

**Draft release notes for upcoming release, boa:**
- Features:
  * [#14](../issues/14) Added a minimal cmdline.txt to the release package
  * Misc tidyups to code
- Fixes:
  * [#31](../issues/31) 80286: Fix booting with Control-Break
  * [#20](../issues/20) Tube ULA: fix for Domesday/SCSI systems
  * [#23](../issues/23) ARM2: fix Debug application crashes
  * [#24](../issues/24) Native ARM: fix to detect code headers in executables
  * [#25](../issues/25) Native ARM: fix to star command processing
  * [#26](../issues/26) Native ARM: fix to cache consistency
  * [#27](../issues/27) Native ARM Pi 3 only: fix BAS135 crash
  * [#16](../issues/16) 32016 Pi 3 only: CLOCKSP diagnostics
  * [#17](../issues/17) 32016: Fix rounding error printing floating point numbers
  * [#18](../issues/18) 32016: Fix Escape handling in Basic
  * [#28](../issues/28) 32016: Fix BAS32F misalignment abort
  * Misc improvements to Z80 emulation
  * Misc improvements to SWI handlers in ARM cores
- Potential enhancements not yet merged:
  * Fix to 6809 ROM
  * Various small speedup changes including specifically for Pi 3
  * Accurate speed throttling for 6502 core
  * Improved interface for speed control

**Ideas for Future Work:**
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
- Faster Z80 Co Processor
- Improve boot message from native ARM Co Pro ??done??
- Pass 6502 slow down factor using cmdtxt file and/or a variant of *fx 151

**Cobra Release (preliminary, will promote these to issues):**
- TODO

**Diamond Back Release (preliminary, will promote these to issues):**
- TODO
