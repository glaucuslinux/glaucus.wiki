glaucus initially started out as a hobby project called snail, and has thus been under development for 2 years now.

The aim was to create an extremely minimal Linux based operating system that would run on modern hardware and require less than 1MB of RAM to run.

Experimentation started with the lightest possible alternatives to the current tools used in creating cross-compilation toolchains.

I've spent a good amount time experimenting with different toolchains using various components other than GNU. I initially started with tcc and elfutils/elftoolchain but it failed to build a complete sbase... I then switched to pcc and elfutils/elftoolchain, and it was much better, as I was able to compile all sbase tools but its optimization was really lacking, as the binaries that resulted from gcc -Os were smaller than those from pcc -Os. I then ditched elfutils/elftoolchain completely as they don't work well with musl and neither includes the entire tools offered by binutils (so you'll end up with a mixture of both trying to cover up the basic tools offered by binutils), so I was stuck with gcc and binutils.

I didn't try LLVM as I was trying to limit the amount of cerata using c++, but I tested libc++ once and libstdc++ was faster (due to regressions in libc++). I didn't try lld yet, as I was interested in gold but, I went back to bfd/ld after I knew that gold doesn't build with musl unless PIE is enabled (I didn't plan on using PIE early on, but I'm considering it for thompsoni).

I might try lld in the distant future and maybe give GOLD another chance, but I won't be changing the design of the toolchain, especially after I got it working with the optimizations I'm using.
* The initial stage of trial and error took around 8 months. I tried every possible toolchain combination with compilers ranging from `tcc`, `scc`, `pcc` and `gcc` to binary utilities ranging from `elfutils`, `elftoolchain` and `binutils` to standard C libraries ranging from `uClibc`, `uClibc-ng`, `dietlibc` and `musl`.

The initial goal was to test each combination, and attempt a complete build of all suckless sbase tools followed by libressl.

I noticed that `tcc` was really fast but failed to build all suckless sbase tools and libressl and thus failed the test. `pcc` was a close contender as it passed the test successfully, but the resulting binaries were noticeably bigger than `gcc`'s even at the same optimization level. So I was stuck with `gcc` for the compiler.

As for the binary utilities, I ditched `elftoolchain` in favor of `elfutils` because the project wasn't as active, but then found out that `elfutils` doesn't work well with `gcc`; hence, `binutils` was the only option left.

One year later, the goal was accomplished. snail booted successfully and ran in under 1MB of RAM.

![snail](https://github.com/glaucuslinux/screenshots/raw/master/snail.png)

However, snail was extreme, it used an extremely minimal kernel configuration (based on DOTSLASHLINUX kernel configuration guides) and `dash` as its sole shell, suckless sbase and ubase for userland and sinit/svc as an init system/service manager respectively. The root filesystem was also read-only.

glaucus is an attempt to fix snail and turn it into a usable distribution that's not only extremely lightweight, but also highly optimized for performance and much more convenient.