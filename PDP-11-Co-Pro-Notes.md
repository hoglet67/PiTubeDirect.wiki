# Introduction

This page documents various approaches to trying to compile a Pi Spigot written in C, such that it's runnable on the PDP-11 Co Processor.

# Attempt 1 - Compiling on V7 Unix

I followed [these instructions](https://www.jdpressman.com/2015/11/27/how-to-emulate-unix-v7-using-SIMH-(2015).html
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
So this runs fine within Unix V7 on SIMH, but I'd like to be able to run this on the PDP-11 Co Pro.

Tere are a number of problems:

1. Executables on V7 Unix are compiled to run from address 0x0000 (000000) and are generally not position independant. The Co Pro has a table of vectors at address 0, so expects a program to run from 0x0100 (000400).

2. The executable starts with a floating point instruction (setd) that isn't present on the Co Pro.

3. Unix V7 uses [TRAP instructions](https://mdfs.net/Docs/Comp/PDP11/Unix/SYSCalls) to trap to the Kernel, with call parameters enbedded in the code after the trap. The PDP-11 Co Pro uses [EMT instructions](https://mdfs.net/Docs/Books/PDP11CoPro/Technical) (emulator TRAP), with call parameters passed in registers. Somewhat incompatible!

# Attempt 2 - Compiling on Modern Linux using GCC-based PDP-11 Cross Compiler

For the build notes, see :[PDP-11 GCC Cross Compiler](PDP-11-GCC-Cross-Compiler)

This was almost successful, except the Pi Spigot needs 32-bit longs, and the GCC PDP-11 backing generates buggy code for these, such as:
```
  386:    1d40 fffe mov    -2(r5), r0
  38a:    1200               mov    (r0), r0
  38c:    1c01 0002          mov    2(r0), r1
  390:    1066               mov    r1, -(sp)
  392:    1026               mov    r0, -(sp)
  394:    09f7 ff50          jsr    pc, 2e8 <_outhex32>
```
The instructions are 38a and 38c are in the wrong order!

Probably the bug is somewhere in this file:
https://github.com/gcc-mirror/gcc/commits/master/gcc/config/pdp11/pdp11.md


# Attempt 3 - Compiling on Modern Linux using PCC-based PDP-11 Cross Compiler

PCC (Portable C Compiler) is a C compiler that was written by Stephen C. Johnson of Bell Labs in the mid-1970s. A new version of PCC is now maintained by Anders Magnusson. The website is [here](http://pcc.ludd.ltu.se)



Convert from CVS to git:
```
sudo apt-get install cvs cvs2svn
cd ~/pdp11
wget http://pcc.ludd.ltu.se/ftp/pub/pcc/pcc-cvs-20220117.tgz
tar xf pcc-cvs-20220117.tgz
export CVS_ROOT=~/pdp11/pcc-cvs-20220117
cvs init
# Introduction

This page documents various approaches to trying to compile a Pi Spigot written in C, such that it's runnable on the PDP-11 Co Processor.

# Attempt 1 - Compiling on V7 Unix

I followed [these instructions](https://www.jdpressman.com/2015/11/27/how-to-emulate-unix-v7-using-SIMH-(2015).html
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
So this runs fine within Unix V7 on SIMH, but I'd like to be able to run this on the PDP-11 Co Pro.

Tere are a number of problems:

1. Executables on V7 Unix are compiled to run from address 0x0000 (000000) and are generally not position independant. The Co Pro has a table of vectors at address 0, so expects a program to run from 0x0100 (000400).

2. The executable starts with a floating point instruction (setd) that isn't present on the Co Pro.

3. Unix V7 uses [TRAP instructions](https://mdfs.net/Docs/Comp/PDP11/Unix/SYSCalls) to trap to the Kernel, with call parameters enbedded in the code after the trap. The PDP-11 Co Pro uses [EMT instructions](https://mdfs.net/Docs/Books/PDP11CoPro/Technical) (emulator TRAP), with call parameters passed in registers. Somewhat incompatible!

# Attempt 2 - Compiling on Modern Linux using GCC-based PDP-11 Cross Compiler

For the build notes, see :[PDP-11 GCC Cross Compiler](PDP-11-GCC-Cross-Compiler)

This was almost successful, except the Pi Spigot needs 32-bit longs, and the GCC PDP-11 backing generates buggy code for these, such as:
```
  386:    1d40 fffe mov    -2(r5), r0
  38a:    1200               mov    (r0), r0
  38c:    1c01 0002          mov    2(r0), r1
  390:    1066               mov    r1, -(sp)
  392:    1026               mov    r0, -(sp)
  394:    09f7 ff50          jsr    pc, 2e8 <_outhex32>
```
The instructions are 38a and 38c are in the wrong order!

Probably the bug is somewhere in this file:
https://github.com/gcc-mirror/gcc/commits/master/gcc/config/pdp11/pdp11.md


# Attempt 3 - Compiling on Modern Linux using PCC-based PDP-11 Cross Compiler

PCC (Portable C Compiler) is a C compiler that was written by Stephen C. Johnson of Bell Labs in the mid-1970s. A new version of PCC is now maintained by Anders Magnusson. The website is [here](http://pcc.ludd.ltu.se)


Convert from CVS to git:
```
sudo apt-get install cvs cvs2svn
cd ~/pdp11
wget http://pcc.ludd.ltu.se/ftp/pub/pcc/pcc-cvs-20220117.tgz
tar xf pcc-cvs-20220117.tgz
export CVS_ROOT=~/pdp11/pcc-cvs-20220117
cvs init
 cvs2git --blobfile=git-blob.dat  --dumpfile=cvs-dump.dat ~/cvsroot --fallback-encoding=utf8
mkdir pcc.git

mkdir pcc
cvs checkput .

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


