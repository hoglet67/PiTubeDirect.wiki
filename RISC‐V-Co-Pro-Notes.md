# Introduction

The indigo release of PiTubeDirect (under development) includes an experimental RISC-V Co Processor.

More specifically, there is:
* the RISC-V Co Processor itself (Co Pro number 23, based on the [Mini RV32ima](https://github.com/cnlohr/mini-rv32ima) emulator)
* the RISC-V Tube ROM, written in assembler, that provides a MOS-like API
* a low level RISC-V debugger (break points, single step disassembler, etc accessed via the Pi serial port)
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

# RISC-V GCC Toolchain

# Sample Application

# Port of Richard Russell's BBC Basic




# RISC-V BBC Basic




