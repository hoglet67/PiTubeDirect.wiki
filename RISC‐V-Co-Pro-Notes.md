* [Introduction](#introduction)
* [RISC-V Co Processor](#risc-v-co-processor)
* [RISC-V Tube ROM](#risc-v-tube-rom)
* [RISC-V MOS API](#risc-v-mos-api)
* [RISC-V Debugger](#risc-v-debugger)
* [RISC-V GNU Toolchain](#risc-v-gnu-toolchain)
* [Building Sample Application](#building-sample-application)
* [RISC-V BBC Basic](#risc-v-bbc-basic)

# Introduction

The indigo release of PiTubeDirect (under development) includes an experimental RISC-V Co Processor.

More specifically, there is:
* the RISC-V Co Processor itself (Co Pro number 23, based on the [Mini RV32ima](https://github.com/cnlohr/mini-rv32ima) emulator)
* the [RISC-V Tube ROM](https://github.com/hoglet67/PiTubeDirect/blob/indigo-dev-riscv/src/riscv/tuberom_riscv.s), written in assembler, that provides a MOS API
* a low level RISC-V debugger (break points, single step disassembler, etc. accessed via the Pi serial port)
* a standard RISC-V GCC toolchain that allows C/assembler programs to be compiled and linked with newlib-nano
* a sample application (written in C) that calculates Pi
* a port of Richard Russell's BBC Basic that supports 32/64 bit integers and 64-bit floats

This page is an initial attempt at documentation for the above.

# RISC-V Co Processor

The RISC-V Co Processor has been assigned Co Pro number 23, so can be selected using:
```
*FX 151,230,23
<control break>
```
This coprocessor uses the [Mini RV32ima](https://github.com/cnlohr/mini-rv32ima) emulator, which emulates the rv32ima flavour of RISC-V. This includes the 32-bit integer core, plus the multiple/divide and atomic operation extensions.

There is currently no support for floating point at the instruction level, but there are two ways that floating point can be added:
- using a undefined instruction handler and a software emulation
- using a library, such as Newlib-nano that is included with the RISC-V GNU C toolchain

The rational for excluding floating point from the core is to allow the PiTubeDirect RISC-V Co Processor to be compatible with a future hardware RISC-V Co Processor implemented in the FPGA-based Matchbox Co Processor platform. This hardware is very resource limited, and hardware floating point is definitely out of scope. This decision could be revisited in the future.

# RISC-V Tube ROM

The RISC-V Tube ROM provides:
- a full set of MOS APIs invoked using the RISC-V ecall instruction
- a RISC-V interrupt handler (handling the tube interrupt)
- a RISC-V exception handler (handling the dispatch of ecall instructions)
- a small number of built-in *commands
- tube data transfer routines, supporting all transfer modes

Much of this is derived from Jonathan Harston's various Tube ROMs, most notably the [PDP11 Tube ROM](https://mdfs.net/Docs/Books/PDP11CoPro/Technical).

## Build-in Commands

The following commands are built in to the RISC-V Tube ROM
```
*HELP
*GO <address>
*TEST <hex>
*PI <decimal>
```

## RISC-V MOS API

The MOS API makes use of the RISC-V ecall (environment call) instruction, with the following conventions:
- a0..a6 contain the API parameters
- a7 contains the API function number
- on exit, the a0 register typically contains the result

Here is an example of calling OSWRCH:
```
    li      a7, 4
    li      a0, 'X'
    ecall
```
The API function numbers are as follows:
```
    OS_QUIT         0
    OS_CLI          1
    OS_BYTE         2
    OS_WORD         3
    OS_WRCH         4
    OS_NEWL         5
    OS_RDCH         6
    OS_FILE         7
    OS_ARGS         8
    OS_BGET         9
    OS_BPUT        10
    OS_GBPB        11
    OS_FIND        12
    OS_SYS_CTRL    13
    OS_HANDLERS    14
    OS_ERROR       15
```
The API parameters and result registers are specific to the function. The API is based on JHG's [PDP11 MOS API](https://mdfs.net/Docs/Books/PDP11CoPro/Technical).

Here is a current API documentation extracted from the RISC-V Tube ROM source code:
```
# --------------------------------------------------------------
# MOS interface
# --------------------------------------------------------------

# --------------------------------------------------------------
# ECall  0 - OSQUIT - Exit current program
# On entry:
#     no parameters
# On exit:
#     this call does not return
# --------------------------------------------------------------

# --------------------------------------------------------------
# ECall  1 - OSCLI - Send command line to host
# --------------------------------------------------------------
# On entry:
#     a0: pointer to command string, terminated by 0D
# On exit (for a command that runs on the host):
#     t0-t3: undefined, all other registers preserved
# On exit (for a program that runs on the parasite):
#     a0: program result
#     t0-t3: undefined, all other registers as set by the program
# --------------------------------------------------------------

# --------------------------------------------------------------
# ECall  2 - OSBYTE - Call MOS OSBYTE function
# --------------------------------------------------------------
# On entry:
#     a0: OSBYTE A parameter (see AUG)
#     a1: OSBYTE X parameter (see AUG)
#     a2: OSBYTE Y parameter (see AUG)
# On exit:
#     a0: preserved
#     a1: OSBYTE X result
#     a2: OSBYTE Y result (if a0 >= 0x80, otherwise preserved)
#     a3: OSBYTE C result (if a0 >= 0x80, otherwise preserved)
#     t0-t3: undefined, all other registers preserved
# --------------------------------------------------------------

# --------------------------------------------------------------
# ECall  3 - OSWORD - Call MOS OSWORD function
# --------------------------------------------------------------
# On entry:
#     a0: OSWORD number (see AUG)
#     a1: pointer to OSWORD block (see AUG)
# On exit:
#     a0: preserved
#     a1: preserved, OSWORD block updated with response data
#     t0-t3: undefined, all other registers preserved
#
# In addition, for OSWORD 0:
#     a2: response length, or -1 if input terminated by escape
# --------------------------------------------------------------

# --------------------------------------------------------------
# ECall  4 - OSWRCH - Write character to output stream
# --------------------------------------------------------------
# On entry:
#     a0: character to output
# On exit:
#     a0: preserved
#     t0-t3: undefined, all other registers preserved
# --------------------------------------------------------------

# --------------------------------------------------------------
# ECall  5 - OSNEWL - Write <NL><CR> to output stream
# --------------------------------------------------------------
# On entry:
#     no parameters
# On exit:
#     t0-t3: undefined, all other registers preserved
# --------------------------------------------------------------

# --------------------------------------------------------------
# ECall  6 - OSRDCH - Wait for character from input stream
# --------------------------------------------------------------
# On entry:
#     no parameters
# On exit:
#     a0: character read from input, or -1 if escape pressed
#     t0-t3: undefined, all other registers preserved
# --------------------------------------------------------------

# --------------------------------------------------------------
# ECall  7 - OSFILE - Read/write a whole files or its attributes
# --------------------------------------------------------------
# On entry:
#     a0: function (see AUG)
#     a1: pointer to filename, terminated by zero
#     a2: pointer to 16-byte block containing:
#            load  address (4 bytes)
#            exec  address (4 bytes)
#            start address (4 bytes)
#            end   address (4 bytes)
# On exit:
#     a0: result
#     a1: preserved
#     a2: preserved, block updated with response data
#     t0-t3: undefined, all other registers preserved
# --------------------------------------------------------------

# --------------------------------------------------------------
# ECall  8 - OSARGS - Read/write an open files's arguments
# --------------------------------------------------------------
# On entry:
#     a0: function (see AUG)
#     a1: file handle
#     a2: 32-bit value to read/write (Note: NOT a block pointer)
# On exit:
#     a0: preserved (except for a0=0 a1=0, where its the FS number)
#     a1: preserved
#     a2: 32-bit value to read/write (updated for a read operation)
#     t0-t3: undefined, all other registers preserved
# --------------------------------------------------------------

# --------------------------------------------------------------
# ECall  9 - OSBGET - Get a byte from open file
# --------------------------------------------------------------
# On entry:
#     a1: file handle
# On exit:
#     a0: byte read (0..255), or -1 if EOF reached
#     a1: preserved
#     t0-t3: undefined, all other registers preserved
# --------------------------------------------------------------

# --------------------------------------------------------------
# ECall 10 - OSBPUT - Put a byte to an open file
# --------------------------------------------------------------
# On entry:
#     a0: byte to write
#     a1: file handle
# On exit:
#     a0: preserved
#     a1: preserved
#     t0-t3: undefined, all other registers preserved
# --------------------------------------------------------------

# --------------------------------------------------------------
# ECall 11 - OSGBPB - Read or write multiple bytes
# --------------------------------------------------------------
# On entry:
#     a0: function (see AUG)
#     a1: pointer to 13-byte block containing:
#            file handle                 (1 byte)
#            start address of data       (4 bytes)
#            number of bytes to transfer (4 bytes)
#            sequential file pointer     (4 bytes)
# On exit:
#     a0: preserved
#     a1: preserved, block updated with response data
#     a2: result (0 = ok; 1 = fail, same a C on 6502 API)
#     t0-t3: undefined, all other registers preserved
# --------------------------------------------------------------

# --------------------------------------------------------------
# ECall 12 - OSFIND - Open or Close a file
# --------------------------------------------------------------
# On entry:
#     a0: function (see AUG)
#     a1: file handle                          (if close file), or
#         pointer to filename terminated by 0D (if open file)
# On exit:
#     a0=zero or handle
#     t0-t3: undefined, all other registers preserved
# --------------------------------------------------------------

# --------------------------------------------------------------
# ECall 13 - OS SYSTEM CONTROL - Miscellaneous
# --------------------------------------------------------------
#
# TODO: this call is not implemented yet
#
# On entry:
#     a0: function
# On exit:
#     a0: result
#     t0-t3: undefined, all other registers preserved
# Only one function is currently defined:
#     a0 = &01: setup new program enviroment. This must be called by
#     code that wants to become the current program instead of being
#     transient code. The current program is re-entered at Soft Break.
# --------------------------------------------------------------

# --------------------------------------------------------------
# ECall 14 - OS HANDLERS - Reads/writes environment handlers
#                          or EMT dispatch table entries.
# --------------------------------------------------------------
#
# TODO: this call is only partly implemented
#
# a0 >= 0: Reads or writes EMT dispatch address
#
# On entry:
#     a0: EMT number
#     a1: address of EMT routine, or zero to read
# On exit:
#     a0: preserved
#     a1: previous EMT dispatch address
#
# a0 < 0: Reads or writes environment handler:
#
# On entry:
#     a0: Environment handler number
#     a1: address of environment hander or zero to read
#     a2: address of environment data block or zero to read
# On exit:
#     a0: preserved
#     a1: previous environment handler address
#     a2: previous environment data address
#
# Environment handler numbers are:
#     a0     a1                   a2
#     &FFFF  Exit handler         version
#     &FFFE  Escape handler       Escape flag (one byte)
#     &FFFD  Error handler        Error buffer (256 bytes)
#     &FFFC  Event handler        unused
#     &FFFB  Unknown IRQ handler  (used during data transfer)
#     &FFFA  (used during EMT)    EMT dispatch table (512 bytes)
#
# Internal handlers:
#     &FFF9  LPTR                 ADDRHI
#     &FFF8  MEMBOT               MEMTOP
#     &FFFA  ADDR                 TRANS
#     &FFFB  PROG                 MISC+ESCFLG
#
# The Exit handler is entered with a0=return value.
#
# The Escape handler is entered with a0=new escape state in
# b6, must preserve all registers other than a0 and return
# with RTS PC.
#
# The Error handler is entered with a0=>error block. Note that
# this may not be the address of the error buffer, the error
# buffer is used for dynamically generated error messages.
#
# The Event handler is entered with a0,a1,a2 holding the event
# parameters, must preserve all registers, and return with RTS PC.
#
# The Unknown IRQ handler must preserve all registers, and
# return with RTI.
# --------------------------------------------------------------

# --------------------------------------------------------------
# ECall 15 - OS ERROR - invoke the current error handler
# --------------------------------------------------------------
# On entry:
#     the error block should follow the ecall instruction
# On exit:
#     this call does not return
# --------------------------------------------------------------
```

# RISC-V Debugger

The RISC-V Debugger works the same as the other PiTubeDirect debuggers.

To use it, edit the config.txt file to select the debug kernel, and connect a Pi Serial cable to the serial port on the PiTubeDirect level shifter.

The Help command lists the available commands:
```
>> help
PiTubeDirect debugger
    cpu = RISCV
   base = 16
  width =  8 bits (1 byte)

Commands:
    info 
    help [ <command> ]
continue 
    step [ <num instructions> ]
    next 
    regs [ <name> [ <value> ]]
   traps 
     dis <start> [ <end> ]
    fill <start> <end> <data>
     crc <start> <end>
     mem <start> [ <end> ]
      rd <address>
      wr <address> <data>
   trace <interval> 
   clear <address> | <number>
    list 
  breakx <address> [ <mask> ]
  watchx <address> [ <mask> ]
  breakr <address> [ <mask> ]
  watchr <address> [ <mask> ]
  breakw <address> [ <mask> ]
  watchw <address> [ <mask> ]
    base 8 | 16
   width 8 | 16 | 32
```

# RISC-V GNU Toolchain

To compile C programs to run on the RISC-V Coprocessor, you need to build the [RISC-V GNU toolchain](https://github.com/riscv-collab/riscv-gnu-toolchain) with some options specific to the RISC-V architecture used by PiTubeDirect:

Create a directory for the RISC-V GCC binaries:
```
sudo mkdir /opt/riscv
sudo chown $USER:$USER /opt/riscv
```
Clone the main RISC-V GNU repository:
```
git clone https://github.com/riscv/riscv-gnu-toolchain
cd riscv-gnu-toolchain
```
Install the prerequisites needed by the build:
```
sudo apt-get install autoconf automake autotools-dev curl python3 python3-pip libmpc-dev libmpfr-dev libgmp-dev gawk build-essential bison flex texinfo gperf libtool patchutils bc zlib1g-dev libexpat-dev ninja-build git cmake libglib2.0-dev
```
(these are the dependencies for Ubuntu, see the [README](https://github.com/riscv-collab/riscv-gnu-toolchain#prerequisites) for other operating systems)

Configure the target toolchain to match PiTubeDirect's Co Processor:
```
./configure --target=riscv32-unknown-elf --prefix=/opt/riscv --with-arch=rv32ima --with-abi=ilp32 
```
And run the build:
```
make
```
The build can take a very long time (hours on an older machine)

When it's complete, you should have the following binaries available:
```
$ ls -l /opt/riscv/bin/
total 493664
-rwxr-xr-x 1 dmb dmb   5677944 Jul 29 12:16 riscv32-unknown-elf-addr2line
-rwxr-xr-x 2 dmb dmb   5918048 Jul 29 12:16 riscv32-unknown-elf-ar
-rwxr-xr-x 2 dmb dmb   8469368 Jul 29 12:16 riscv32-unknown-elf-as
-rwxr-xr-x 2 dmb dmb   7014016 Jul 29 13:17 riscv32-unknown-elf-c++
-rwxr-xr-x 1 dmb dmb   5624176 Jul 29 12:16 riscv32-unknown-elf-c++filt
-rwxr-xr-x 1 dmb dmb   7007296 Jul 29 13:17 riscv32-unknown-elf-cpp
-rwxr-xr-x 1 dmb dmb    282992 Jul 29 12:16 riscv32-unknown-elf-elfedit
-rwxr-xr-x 2 dmb dmb   7014016 Jul 29 13:17 riscv32-unknown-elf-g++
-rwxr-xr-x 2 dmb dmb   6991176 Jul 29 13:17 riscv32-unknown-elf-gcc
-rwxr-xr-x 2 dmb dmb   6991176 Jul 29 13:17 riscv32-unknown-elf-gcc-12.2.0
-rwxr-xr-x 1 dmb dmb    167384 Jul 29 13:17 riscv32-unknown-elf-gcc-ar
-rwxr-xr-x 1 dmb dmb    167272 Jul 29 13:17 riscv32-unknown-elf-gcc-nm
-rwxr-xr-x 1 dmb dmb    167288 Jul 29 13:17 riscv32-unknown-elf-gcc-ranlib
-rwxr-xr-x 1 dmb dmb   4810480 Jul 29 13:17 riscv32-unknown-elf-gcov
-rwxr-xr-x 1 dmb dmb   3459136 Jul 29 13:17 riscv32-unknown-elf-gcov-dump
-rwxr-xr-x 1 dmb dmb   3727552 Jul 29 13:17 riscv32-unknown-elf-gcov-tool
-rwxr-xr-x 1 dmb dmb 151378264 Jul 29 13:39 riscv32-unknown-elf-gdb
-rwxr-xr-x 1 dmb dmb      4627 Jul 29 13:39 riscv32-unknown-elf-gdb-add-index
-rwxr-xr-x 1 dmb dmb   6373608 Jul 29 12:16 riscv32-unknown-elf-gprof
-rwxr-xr-x 4 dmb dmb   9062016 Jul 29 12:16 riscv32-unknown-elf-ld
-rwxr-xr-x 4 dmb dmb   9062016 Jul 29 12:16 riscv32-unknown-elf-ld.bfd
-rwxr-xr-x 1 dmb dmb 196518032 Jul 29 13:17 riscv32-unknown-elf-lto-dump
-rwxr-xr-x 2 dmb dmb   5746992 Jul 29 12:16 riscv32-unknown-elf-nm
-rwxr-xr-x 2 dmb dmb   6573960 Jul 29 12:16 riscv32-unknown-elf-objcopy
-rwxr-xr-x 2 dmb dmb   9496320 Jul 29 12:16 riscv32-unknown-elf-objdump
-rwxr-xr-x 2 dmb dmb   5918072 Jul 29 12:16 riscv32-unknown-elf-ranlib
-rwxr-xr-x 2 dmb dmb   4591992 Jul 29 12:16 riscv32-unknown-elf-readelf
-rwxr-xr-x 1 dmb dmb   9295384 Jul 29 13:39 riscv32-unknown-elf-run
-rwxr-xr-x 1 dmb dmb   5667760 Jul 29 12:16 riscv32-unknown-elf-size
-rwxr-xr-x 1 dmb dmb   5685432 Jul 29 12:16 riscv32-unknown-elf-strings
-rwxr-xr-x 2 dmb dmb   6573960 Jul 29 12:16 riscv32-unknown-elf-strip
```
To makes these commands available, add /opt/riscv/bin to your path:
```
export PATH=/opt/riscv/bin:$PATH
```
# Building Sample Application

TODO:

# RISC-V BBC Basic

TODO:



