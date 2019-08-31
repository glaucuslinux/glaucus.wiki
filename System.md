## The Core System
The core system is made up of 22 cerata:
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

## The Required Time for Building
The entire build process takes around 20 minutes for the core cerata.

## Numbers
* Size: The resulting glaucus system is around 18MB in size
* RAM Usage: The resulting glaucus system requires less than 6MB of RAM to boot and around 32MB to run smoothly.
* CPU Usage: Almost non-existent when in idle