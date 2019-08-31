# Building from Source
## Things to Keep in Mind
* Building all glaucus cerata from source requires at least 30GB of free space
* Uses the latest and greatest upstream sources with minor to no changes (closest to upstream as possible)
* The build process is inspired from LFS, CLFS and ALFS
* The build process is entirely automated

## The Core System
The core system is made up of 22 cerata:
* musl
* mawk (two-step build)
* skalibs
* execline
* s6
* utmps (need to be built before user base to leverage from the utmpx.h)
* byacc
* suckless sbase
* suckless ubase 
* lobase (the Linux port of OpenBSD base)
* suckless smdev (builds successfully, but device detection isn't working yet)
* suckless nldev (builds successfully, but device detection isn't working yet)
* suckless nlmon (builds successfully, but device detection isn't working yet)
* suckless nltrigger (builds successfully, but device detection isn't working yet)
* netbsd-curses
* procps (top built with netbsd-curses)
* dash (for running scripts) (can be removed reducing the total number of core cerata to 21)
* loksh (the main user shell)
* e2fsprogs (without libutils-linux)
* linux
* s6-linux-init (the newer versions > 1.0)
* s6-rc
* glaucus-s6-boot-scripts

## The Required Time for Building
The entire build process takes around 20 minutes for the core cerata.

## Numbers
* Size: The resulting glaucus system is around 18MB in size
* RAM Usage: The resulting glaucus system requires less than 6MB of RAM to boot and around 32MB to run smoothly.
* CPU Usage: Almost non-existent when in idle