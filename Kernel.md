# The Linux Kernel
glaucus uses the Linux kernel built from the latest upstream sources with configuration options into render it bootable.

Its configuration options are inspired from the famous [DOTSLASHLINUX Kernel Configuration Guides](https://web.archive.org/web/20180226135953/https://www.dotslashlinux.com/post/the-linux-kernel-configuration-guide-part-1-introduction/), who also happens to be the lead developer of glaucus ;)

## TODO
* Explain the reason behind enabling each configuration option
* Apply [Ultra Kernel Samepage Merging patch](https://github.com/dolohow/uksm/tree/master/v5.x)
* Consider applying certain patches from the [Clear Linux OS project](https://github.com/clearlinux-pkgs/linux)
* Building the Linux kernel with custom optimization flags