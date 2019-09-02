# TODO

1. Fix smdev/nldev/nltrigger/nlmon

2. Replace musl malloc with Jemalloc (always without relying on environment variable)

3. Fix jemalloc segfault (at ip)

4. Disable/Enable stuff that are auto detected

5. Fix errors when adding -L$GLAD/usr/lib to LDFLAGS

6. Create a bootable image capable of building itself from source

7. Apply K&R (tabs = 2 spaces) shell syntax styles

8. Check licenses and dependencies


9. Switch back to -march=x86-64 for release of cerata on github

10. Fill in the README files for all cerata

11. Give approximate time needed to compile each package based on my CPU

12. Make pkgconf conflicts pkg-config

13. Remove double quotes from most *_CFLAGS variables

14. Create a variables file for building Xorg.... to get all packages reading its variables

15. Reconfigure the Linux Kernel

16. Fix packages that need a separate build dir only, and those that need source modification

17. Fix graphics and start SwayWM

18. Remove double quotes from variables that don't need it

19. Remove -e from single expression seds

20. Remove quotes from sed expressions? (That's not possible, as it would give errors with sed)

21. Replace *_CFLAGS and *_LIBS with CFLAGS/CPPFLAGS and LIBS only and see if it works.

22. Disable Libdatrie and libthai support from pango and see if it works

23. Harden the toolchain and executables (SSP and PIE)

24. A simple package manager with the name Radula

25. gcompat for running glibc executables on musl