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
1. linux
2. binutils
3. gmp
4. mpfr
5. mpc
6. gcc (first build)
7. musl
8. isl
9. zstd
10. gcc (second and final build)

## Building Instructions
After having created the glaucus user and cloned the glaucus repository into `/home/glaucus`, you'll need to grep all the git submodules of the cerata above:

```shell
cd /home/glaucus
```

Now run:
```shell
time dash scripts/toolchain/run.sh
```

## Time of Compilation
It should take anywhere from 70 to 90 minutes on a mid-tier CPU for the toolchain to build successfully.

For example, it takes anywhere from 65 to 75 minutes on my Intel Core i7 4700MQ.

Please report the time it took to build the toolchain here:
* Email: firasuke@gmail.com
* Reddit: [r/glaucus](https://www.reddit.com/r/glaucus)