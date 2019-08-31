# System
glaucus' cerata have been currently split into two flavors:
1. `core` (23 cerata): the absolute minimal amount of cerata required to get glaucus to boot (dash is optional)
2. `extra` (26 cerata): an additional amount of random cerata that are somewhat stable to build, it also includes some programs like the famous `top` and the best text editor of all times `vim`!

Please take note that the released version of `glaucus-extra` contains both `core` and `extra` cerata.

## glaucus core
glaucus core is made up of 23 cerata built in the following order:
1. musl
2. mawk (two-step build)
3. skalibs
4. execline
5. s6
6. utmps (need to be built before user base to leverage from utmpx.h)
7. byacc
8. suckless sbase
9. suckless ubase 
10. lobase (the Linux port of OpenBSD base)
11. suckless smdev (builds successfully, but device detection isn't working yet)
12. suckless nldev (builds successfully, but device detection isn't working yet)
13. suckless nlmon (builds successfully, but device detection isn't working yet)
14. suckless nltrigger (builds successfully, but device detection isn't working yet)
15. netbsd-curses
16. procps (top built with netbsd-curses)
17. dash (for running scripts) (optional)
18. loksh (the main user shell)
19. e2fsprogs (without libutils-linux)
20. linux
21. s6-linux-init (the newer versions > 1.0)
22. s6-rc
23. glaucus-s6-boot-scripts

### The Required Time for Building
The entire build process takes around 20 minutes for the core cerata.

### Numbers

These numbers are obtained after using the extreme optimizations listed in `scripts/variables` including the dangerous Ofast!

* Size: The resulting glaucus system is around 23MB in size (you can manually remove `/usr/share` to remove the documentation and `/usr/cerata` to remove cerata information and save an additional 6MB, making the final size of `glaucus-core` around 18MB).
* RAM Usage: The resulting glaucus system requires less than 6MB of RAM to boot (but 32MB is recommended because it's QEMU's limit, and in case you wanted to do some work). The entire system uses around 5-6MB of RAM when idle, and around 8-10MB when used normally.
* CPU Usage: Almost non-existent when in idle

For users building glaucus from source, please keep in mind that these numbers will be much smaller after disabling many of the performance related flags in `scripts/variables` and opting for `-Os` instead of the bloated `-Ofast`.

## glaucus extra
glaucus extra is made up of 49 cerata, 23 of which are from glaucus core and the rest are built in the following order:
1. re2c
2. suckless sinit (it's not the current init, just 
3. suckless svc
4. suckless sdhcp
5. bzip2
6. xz
7. zlib
8. libarchive
9. pcre2
10. less
11. OpenBSD mandoc
12. vim (built with netbsd-curses)
13. file
14. iproute2
15. opendoas
16. libressl
17. expat
18. libffi
19. wayland
20. wayland-protocols
21. jemalloc (builds correctly but segfaults with errors when executed)
22. bin86
23. lilo
24. nsss
25. s6-portable-utils
26. s6-linux-utils