# Introduction

Most of this page covers building a GCC cross-compiler for the PDP-11 architecture, using the latest version of binutils (2.37) and gcc (11.2).

This will allow you to compile C code into a.out format PDP-11 binaries that can be used on the PDP-11 Co Pro.

I'm doing this Ubuntu 18.04 - later versions should be fine.

You will need ~4GB of free disk space!

# Install pre-requisites
```
sudo apt-get install libgmp-dev libmpfr-dev libmpc-dev
```
Then create a working directory, in which you will do all the building:
```
mkdir ~/pdp11
```
This can be anywhere you like on your filesystem.

# Building binutils for the PDP-11 target

Download and unpack the latest binutils version from [here](http://ftpmirror.gnu.org/binutils/) (version 2.37 in my case):
```
cd ~/pdp11
wget http://mirror.lyrahosting.com/gnu/binutils/binutils-2.37.tar.gz
tar xf binutils-2.37.tar.gz
```
Create a build directory:
```
cd binutils-2.37
mkdir build-pdp11-aout
cd build-pdp11-aout
```
Configure the build:
```
../configure --target=pdp11-aout --prefix=/usr/local
```
Make (this took 2m 23s minutes on my machine):
```
make
```
If there are no errors then install to the configured location:
```
sudo make install
```
This gives you the following additional commands:
```
pdp11-aout-addr2line
pdp11-aout-ar
pdp11-aout-as
pdp11-aout-c++filt
pdp11-aout-elfedit
pdp11-aout-ld
pdp11-aout-ld.bfd
pdp11-aout-nm
pdp11-aout-objcopy
pdp11-aout-objdump
pdp11-aout-ranlib
pdp11-aout-readelf
pdp11-aout-size
pdp11-aout-strings
pdp11-aout-strip
```
# Building gcc for the PDP-11 target

Download and unpack the latest gcc version from [here](http://ftpmirror.gnu.org/gcc) (version 11.2 in my case):
```
wget http://mirror.lyrahosting.com/gnu/gcc/gcc-11.2.0/gcc-11.2.0.tar.gz
tar xf gcc-11.2.0.tar.gz
```
Create a build directory:
```
cd ~/pdp11
cd gcc-11.2.0
mkdir build-pdp11-aout
cd build-pdp11-aout
```
Configure the build:
```
../configure --target=pdp11-aout --prefix=/usr/local --enable-languages=c,c++ --disable-libstdc++-v3 --disable-libssp --disable-libgfortran --disable-libobjc
```
Make (this took 24m 37s on my machine):
```
make
```
If there are no errors then install to the configured location:
```
sudo make install
```
This gives you the following additional commands:
```
pdp11-aout-c++
pdp11-aout-cpp
pdp11-aout-g++
pdp11-aout-gcc
pdp11-aout-gcc-11.2.0
pdp11-aout-gcc-ar
pdp11-aout-gcc-nm
pdp11-aout-gcc-ranlib
pdp11-aout-gcov
pdp11-aout-gcov-dump
pdp11-aout-gcov-tool
```
Build and install libgcc:
```
make all-target-libgcc
sudo make install-target-libgcc
```
# Testing

To test the GCC cross-compiler, try building the [Pi Spigot example](https://github.com/hoglet67/pdp11pispigot/blob/master/src/spigot.c).

Here are some notes:
```
git clone https://github.com/hoglet67/pdp11pispigot.git
cd pdp11pispigot
pdp11-aout-gcc -nostdlib src/spigot.c src/mathlib.s -o SPIGOT
pdp11-aout-objdump -D SPIGOT > SPIGOT.lst
pdp11-aout-strip -D SPIGOT
```
The file SPIGOT is the a.out format executable (stripped of symbols to reduce it's size). This can be executed directly on the PDP-11 Co Processor.

The file SPIGOT.lst is the assembler listing of the compiled PDP-11 code.

Copying SPIGOT over to a SSD disk is a bit tedious....

You'll need Stephen's MMB/SSD Utilities on your seach path. These can be found [here](https://github.com/sweharris/MMB_Utils/archive/refs/heads/master.zip)

Setup the BBC_FILE environment variable to point to where your BEEB.MMB usually appears:
```
export BBC_FILE=/media/$USER/MMFS/BEEB.MMB
```
(you'll need to adapt this to your system)

Start with Jonathan's PDP11 Utility disc from [here](https://mdfs.net/Software/PDP11/BBCBasic/bbcpdp.ssd) and add the SPIGOT file to it (with addresses of &B000)
```
wget https://mdfs.net/Software/PDP11/BBCBasic/bbcpdp.ssd
echo "$.SPIGOT B000 B000" > SPIGOT.inf
beeb putfile bbcpdp.ssd SPIGOT
```
Copy the modified bbcpdp.ssd onto a free slot in the BEEB.MMB file on the SD card.
```
 beeb dput_ssd 123 bbcpdp.ssd
```
Finally, eject the SD card, put it into the Beeb and power on.


# Limitiations

I've not been able to build successfully the standard C library for PDP-11, so you need to use the -nostdlib option to tell GCC this is not available. A consequence of this is the program entry point needs to be called startup() rather than main().

By default, the size of int type is 16-bits. This can be changed to 32-bits using -mint32

Because the standard C library is not available, only a few basic include files are available, and you will need to do all I/O yourself within your program.

You can see the available include file by doing:
```
find /usr/local/lib/gcc/pdp11-aout/11.2.0/include | sort
/usr/local/lib/gcc/pdp11-aout/11.2.0/include
/usr/local/lib/gcc/pdp11-aout/11.2.0/include/float.h
/usr/local/lib/gcc/pdp11-aout/11.2.0/include/gcov.h
/usr/local/lib/gcc/pdp11-aout/11.2.0/include/iso646.h
/usr/local/lib/gcc/pdp11-aout/11.2.0/include/stdalign.h
/usr/local/lib/gcc/pdp11-aout/11.2.0/include/stdarg.h
/usr/local/lib/gcc/pdp11-aout/11.2.0/include/stdatomic.h
/usr/local/lib/gcc/pdp11-aout/11.2.0/include/stdbool.h
/usr/local/lib/gcc/pdp11-aout/11.2.0/include/stddef.h
/usr/local/lib/gcc/pdp11-aout/11.2.0/include/stdfix.h
/usr/local/lib/gcc/pdp11-aout/11.2.0/include/stdint-gcc.h
/usr/local/lib/gcc/pdp11-aout/11.2.0/include/stdint.h
/usr/local/lib/gcc/pdp11-aout/11.2.0/include/stdnoreturn.h
/usr/local/lib/gcc/pdp11-aout/11.2.0/include/tgmath.h
/usr/local/lib/gcc/pdp11-aout/11.2.0/include/unwind.h
/usr/local/lib/gcc/pdp11-aout/11.2.0/include/varargs.h
```
Jonathan Harston has documented the PDP-11 Client ROM API [here](https://mdfs.net/Docs/Books/PDP11CoPro/Technical).

If you want to output a character, for example, use a function like:
```
void myputchar(char c) {
   asm("mov 4(r5), r0");
   asm("emt 4");
}
```

# Compiling on V7 Unix

Followed [these instructions](https://www.jdpressman.com/2015/11/27/how-to-emulate-unix-v7-using-SIMH-(2015).html
) to get [V7 Unix](https://en.wikipedia.org/wiki/Version_7_Unix) running on SIMH.

Here's a sample session compiling and running a Pi Spigot:
```
$ cat > pi.c
#include <stdio.h>
#define N 3500
main() {
   short r[N + 1], i, k, b, c;
   long d;
   c = 0;
   for (i = 1; i <= N; i++)
      r[i] = 2000;
   for (k = N; k > 0; k -= 14) {
      d = 0;
      i = k;
      for(;;) {
         d += r[i]*10000L;
         b = i*2 - 1;
         r[i] = d%b;
         d /= b;
         i--;
         if (i == 0) break;
         d *= i;
      }
      printf("%.4d", (int)(c + d/10000));
      c = d%10000;
   }
}
$ cc pi.c
$ ls -l a.out
-rwxrwxr-x 1 dmr      5294 Sep 22 08:55 a.out
$ file a.out
a.out:  executable not stripped
$ nm -gn a.out
000000 T start
000074 T _main
000542 T _printf
000616 T __doprnt
001732 T pfloat
001732 T pgen
001732 T pscien
001744 T __strout
002244 T __flsbuf
002606 T _fflush
002730 T __cleanu
002766 T _fclose
003130 T _exit
003146 T _malloc
003640 T _free
003676 T _realloc
004150 T _isatty
004220 T _stty
004252 T _gtty
004304 T _close
004332 T _ioctl
004400 T _sbrk
004452 T _brk
004512 T _write
004554 T aldiv
005062 T almul
005136 T cerror
005154 T ldiv
005436 T lmul
005504 T lrem
005742 T csv
005756 T cret
006120 D __iob
006360 D __lastbu
006406 B __sobuf
007406 B __sibuf
010406 B _errno
010410 B _environ
010426 B _end
$ a.out
031410592605358097930238406264033830279502880419701693099370510508209074940459203078016400628602089098620803408253042110706709821048080651302823066407093084460955058202317025350940801284081110745002841027001938052110555096440622904895049300381906442088100975606593034460128407564082330786708316052710201909140564805669023460348061040543206648021330936007260024910412703724058700660063150588107488015200920906282092540917015360436708925090360110330503054088200466502138041460951904151016090433005727036507595091950309201861017380193206117093100511805480074460237909627049560735108857052720489102279038180301109491029830367303624040650664308600213904946039520247307190070210798609430702707053092170176209317067520384607481084670669405130200005681027140526305608027780577103427057780960901736037170872104684040900122409534030140654905853071050792027960892508923054200199506112012900219608640344018150981306297074770130909605018700721103499099990837209780049950105907317032810609603185095020445904553046900830206425022300825303446085030526109311088170101003103783087520886508753032080381402061071770669104730035980253409042087550468703115095620863808235037870593705195077810857708053021710226806610300109278076610119509092016420198
```

I'd like to be able to run this directly on the PDP-11 Co Pro, but there are a number of issues:

1. It loads to address 0x0000 (000000) and is not position independant. The Co Pro has a table of vectors at address 0, so expects a program to run from 0x0100 (000400).

2. It seems to start with floating point opcode (setd) that isn't present on the Co Pro.

3. Unix V7 uses [TRAP instructions](https://mdfs.net/Docs/Comp/PDP11/Unix/SYSCalls) to trap to the Kernel, with call parameters enbedded in the code after the trap. The PDP-11 Co Pro uses [EMT instructions](https://mdfs.net/Docs/Books/PDP11CoPro/Technical) (emulator TRAP), with call parameters passed in registers. Somewhat incompatible!

# Experimenting with the Portable C Compiler

This has a PDP-11 target, and is available here:
- http://pcc.ludd.ltu.se/

Convert from CVS to git:
```

```
Configuring:
```
./configure --target=pdp11-bsd --prefix=/usr/local --libexecdir=/usr/local/libexec/pcc --with-assembler=pdp11-aout-as --with-linker=pdp11-aout-ld
```


# Useful links

- [Developing for a PDP-11](http://docs.cslabs.clarkson.edu/wiki/Developing_for_a_PDP-11)
- [Diane's PDP-11 Page](http://www.diane-neisius.de/pdp11/index_E.html)
- [subgeniuskitty - PDP-11 Cross-Compiling - Building a cross compiler with GCC for pdp11-aout.](https://subgeniuskitty.com/development/pdp-11/modern_c_software_development/pdp11-cross-compiler)
- [C Programming on a bare metal PDP-11](https://www.teckelworks.com/2020/03/c-programming-on-a-bare-metal-pdp-11/)
- [BBC Basic for the PDP-11](https://mdfs.net/Software/PDP11/BBCBasic) (Jonathan Harston)
- [PDP-11 CoProcessor Technical Reference](https://mdfs.net/Docs/Books/PDP11CoPro/Technical) (Jonathan Harston)
- [MMB/SSD Utils in perl](https://sweh.spuddy.org/Beeb/mmb_utils.html) (Stephen Harris)

