# Screenshots

## Extremely Lightweight

* glaucus is extremely lightweight, requiring only `33MB` to boot on QEMU and using under `6MB` of RAM when idle even when after being built with performance flags (like `Ofast` and others) that are known to bloat and slow executables

  ![lightweight](https://github.com/firasuke/glaucus/raw/master/screenshots/lightweight.png)


## Minimal and Clean Supervision Tree

* glaucus also comes with a `s6-svscan`-based supervision tree that's both minimal and clean:

  ![top](https://github.com/firasuke/glaucus/raw/master/screenshots/top.png)

  ![top2](https://github.com/firasuke/glaucus/raw/master/screenshots/top2.png)


## Minimal and Clean Root Filesystem

* glaucus uses the latest Filesystem Hierarchy Standard (FHS) and has a minimal and clean root filesystem

  ![fhs](https://github.com/firasuke/glaucus/raw/master/screenshots/fhs.png)

  ![fhs2](https://github.com/firasuke/glaucus/raw/master/screenshots/fhs2.png)


## Bleeding Edge

* glaucus is bleeding edge as it fetches the latest sources available from upstream repositories for all cerata

  ![uname](https://github.com/firasuke/glaucus/raw/master/screenshots/uname.png)


## Convenient

* glaucus doesn't sacrifice convenience even though it's extremely minimal, for example the main user shell `loksh` supports command completion and history despite being much smaller and much faster than `bash`. `dash` is also included and is the default shell responsible for running all of glaucus' scripts

  ![loksh](https://github.com/firasuke/glaucus/raw/master/screenshots/loksh.png)

  ![loksh2](https://github.com/firasuke/glaucus/raw/master/screenshots/loksh2.png)


* glaucus also has `mandoc` for manual pages formatting, in case you decided to keep your manual pages installed

  ![mandoc](https://github.com/firasuke/glaucus/raw/master/screenshots/mandoc.png)


* glaucus even has `vim` compiled to be as minimal as possible with `netbsd-curses`

  ![vim](https://github.com/firasuke/glaucus/raw/master/screenshots/vim.png)

  ![vim2](https://github.com/firasuke/glaucus/raw/master/screenshots/vim2.png)

  ![vim3](https://github.com/firasuke/glaucus/raw/master/screenshots/vim3.png)

  ![vim4](https://github.com/firasuke/glaucus/raw/master/screenshots/vim4.png)