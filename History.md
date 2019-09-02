# History

* glaucus started as a hobbyist project called snail back in late 2017.

* The goal was to create an extremely minimal Linux based operating system that would run on modern hardware and require less than 1MB of RAM to run.

* So I started experimenting with the lightest possible alternatives to the current tools used in creating cross-compilation toolchains.

* The initial stage of trial and error took around 8 months. I tried every possible toolchain combination with compilers ranging from `tcc`, `scc`, `pcc` and `gcc` to binary utilities ranging from `elfutils`, `elftoolchain` and `binutils` to standard C libraries ranging from `uClibc`, `uClibc-ng`, `dietlibc` and `musl`.

* The initial goal was to test each combination, and attempt a complete build of all suckless sbase tools followed by libressl.

* I noticed that `tcc` was really fast but failed to build all suckless sbase tools and libressl and thus failed the test. `pcc` was a close contender as it passed the test successfully, but the resulting binaries were noticeably bigger than `gcc`'s even at the same optimization level. So I was stuck with `gcc` for the compiler.

* As for the binary utilities, I ditched `elftoolchain` in favor of `elfutils` because the project wasn't as active, but then found out that `elfutils` doesn't work well with `gcc`; hence, `binutils` was the only option left.

* One year later, the goal was accomplished. snail booted successfully and ran in under 1MB of RAM.

  ![snail](https://github.com/firasuke/glaucus/raw/master/screenshots/snail.png)

* However, snail was extreme, it used an extremely minimal kernel configuration (based on DOTSLASHLINUX kernel configuration guides) and `dash` as its sole shell, suckless sbase and ubase for userland and sinit/svc as an init system/service manager respectively. The root filesystem was also read-only.

* glaucus is an attempt to fix snail and turn it into a usable distribution that's not only extremely lightweight, but also highly optimized for performance and much more convenient.