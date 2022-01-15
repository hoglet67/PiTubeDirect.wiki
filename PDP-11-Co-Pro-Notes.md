# Introduction

Most of this page covers building a GCC cross-compiler for the PDP-11 architecture.

I'm doing this Ubuntu 18.04 - later versions should be fine.

You will need ~4GB of free disk space!

# Install pre-requisites
```
sudo apt-get install libgmp-dev libmpfr-dev libmpc-dev
```
# Building binutils for the PDP-11 target

Download and unpack the latest binutils version from [here](http://ftpmirror.gnu.org/binutils/) (version 2.37 in my case):
```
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
Make (this took about 2m 23s minutes on my machine):
```
make
```
If there are no errors then install to the configured location:
```
make install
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
cd gcc-11.2.0
mkdir build-pdp11-aout
cd build-pdp11-aout
```
Configure the build:
```
../configure --target=pdp11-aout --prefix=/usr/local --enable-languages=c,c++ --disable-libstdc++-v3 --disable-libssp --disable-libgfortran --disable-libobjc
```
Make (this took about 15 minutes on my machine):
```
make
```
If there are no errors then install to the configured location:
```
make installl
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
Build libgcc:
```
make all-target-libgcc
install-target-libgcc
```
# Testing

Try building the [Pi Spigot example](https://github.com/hoglet67/pdp11pispigot/blob/master/src/spigot.c)
```
git clone https://github.com/hoglet67/pdp11pispigot.git
cd pdp11pispigot
pdp11-aout-gcc -nostdlib src/spigot.c -l:/usr/local/lib/gcc/pdp11-aout/11.2.0/libgcc.a -o SPIGOT
pdp11-aout-objdump -D SPIGOT > SPIGOT.lst
pdp11-aout-strip -D SPIGOT
```

# Useful links

- [Developing for a PDP-11](http://docs.cslabs.clarkson.edu/wiki/Developing_for_a_PDP-11)
- [Diane's PDP-11 Page](http://www.diane-neisius.de/pdp11/index_E.html)
- [subgeniuskitty - PDP-11 Cross-Compiling - Building a cross compiler with GCC for pdp11-aout.](https://subgeniuskitty.com/development/pdp-11/modern_c_software_development/pdp11-cross-compiler)
