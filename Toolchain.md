# x86_64-pc-linux-musl Cross-compilation Toolchain
In order to build glaucus, you need to build a cross-compilation toolchain. And as tedious as it may sound, glaucus has simplified and automated the entire process necessary to build such toolchain.

## Features
* Latest upstream sources for all cerata
* Single builds for both binutils, gcc prerequisites and musl
* A double build for gcc
* Graphite loop optimizations with latest upstream ISL
* Link Time Optimization (LTO)
* Zstandard (zstd) compression for LTO bytecode (Zlib as a fallback compression method and is used only when zstd compression isn't possible)

## Cerata (Order is honored)
* linux
* binutils
* gmp
* mpfr
* mpc
* gcc (first build)
* musl
* isl
* zstd
* gcc (second and final build)