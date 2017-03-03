**Known Issues in [Anaconda Release](http://stardot.org.uk/forums/viewtopic.php?p=158822#p158822) (2017-01-19):**
- see https://github.com/hoglet67/PiTubeDirect/issues
- see also fixes in next release, below

**Draft release notes for upcoming release, boa:**
- Features:
  * [#14](../issues/14) Added a minimal cmdline.txt to the release package
  * [#32](../issues/32) Improved boot message for native ARM Co Pro
  * Accurate speed throttling for 6502 core and improved interface for speed control
  * Various small speedup changes including specifically for Pi 3
  * 32016 Emulation code synced up with B-Em version (mostly cosmetic)
  * Misc code tidyups
- Fixes:
  * Tube ULA (for all CPUs):
    * [#20](../issues/20) fix for Domesday/SCSI systems
    * [#21](../issues/21) fix Type 2/3 transfers for network file systems
  * 80x86 core:
    * [#31](../issues/31) fix booting with Control-Break
    * [#39](../issues/39) fix SIN/COS/TAN in BBC Basic
    * [#40](../issues/40) fix LIST in BBC Basic
    * [#42](../issues/42) fixes to PUSH, DAA, DAS, 0B opcodes
    * Other misc improvements
  * ARM2 core (ARM Evaluation System)
    * [#23](../issues/23) fix Debug application crashes
  * Native ARM (something like a GHz version of ARM Eval System)
    * [#24](../issues/24) fix to detect code headers in executables
    * [#25](../issues/25) fix to star command processing
    * [#26](../issues/26) fix to cache consistency
    * [#36](../issues/36) fix BAS135 inability to SAVE
    * Fixes to OS_GetEnv() [(Pull request #45 from JGH)](https://github.com/hoglet67/PiTubeDirect/pull/45)
    * Pi 3 only: [#27](../issues/27) fix BAS135 crash
  * 6809 core:
    * [#34](../issues/34) 6809: fix Escape handling in Basic
  * Nat Semi 32016 core:
    * [#17](../issues/17) fix rounding error printing floating point numbers
    * [#18](../issues/18) fix Escape handling in Basic
    * Pi 3 only: [#16](../issues/16) CLOCKSP diagnostics
    * Pi 3 only: [#28](../issues/28) Fix BAS32F misalignment abort
  * Misc improvements to Z80 emulation

**Ideas for Future Work:**
- Add the GCC version to the REM metadata
- Faster booting: Move to GCC 6.x for smaller kernels (currently issue with Pi 3 code generation)
- Faster booting: Reduce size of BSS region
- Faster booting: Investigate why currently Pi 2/3 much slower to start
- Get LED to work on more models (Pi 2/3 might be hard)
- Update Pi One kernel to detect model and adjust GPIO dynamically
- Interrupt driven serial output driver
- Implement new PDP-11 Co Processor
- Faster Z80 Co Processor

**Cobra Release (preliminary, will promote these to issues):**
- TODO

**Diamond Back Release (preliminary, will promote these to issues):**
- TODO