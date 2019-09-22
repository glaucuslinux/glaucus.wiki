# For Awesome Voyagers
Voyagers are glaucus' maintainers and testers (refer to the naming convention).

This section will be removed in the future once, the redesign process of the toolchains is complete!

Currently the native toolchain is hanging on stage 1 GCC with this stupid error:
```C
checking for library containing strerror... configure: error: Link tests are not allowed after GCC_NO_EXECUTABLES.
```

In this section I'll describe the process of setting the glaucus environment.


# Cloning glaucus

One thing you need to understand is that glaucus shouldn't cloned by your regular into a regular directory in your regular user's home folder. Instead, you're expected to create a new user with the name `glaucus`, and clone glaucus as its home directory (not into, the home of the glaucus user is the git repo itself).


## Things to Keep in Mind
* Building all glaucus cerata from source requires at least 30GB of free space
* Uses the latest and greatest upstream sources with minor to no changes (closest to upstream as possible)
* The build process is inspired from LFS, CLFS, ALFS and recently MLFS
* The build process is entirely automated
* Please make sure that `bash`, `dash`, `rsync`, `patch`, `sed`, `awk` and `install` are installed
* cerata currently have 3 different designs for their `ceras` scripts, but only one is currently the latest (the other two will be moved to the new style once I get this native toolchain to work):
  1. The oldest design is a single ceras file in any cerata folder (example cerata/svc/ceras). This is similar to crux's Pkgfiles, as it includes some information about the package before running the `build()` command.
  2. The older design which is also a singe ceras script that contains 4 different functions (prepare && configure && build && install). Not only it is hard to specify these per cerata, but it'll result in the build process failing if any command shared the same function names (you may see `prepare` or `prepare_toolchain` or `prepare_cross` or `prepare_system` for the implementation of the prepare function for different purposes, all these refer to the older design.
  3. The latest design which is the one used now and the current working one. It contains a `ceras` folder for every cerata (for example gcc has `gcc/ceras`) which is a folder than contains several `*.ceras` scripts intended for the different 4 purposes of glaucus (`cross`, `toolchain`, `chroot` and `system`). Some cerata might not be used in the chroot process but only in `cross` and `system` for example, hence they'll only have a `cross.ceras` and a `system.ceras`, so it's not necessary to have all 4, as only one will run depending on the building script being run). The `ceras` folder also contains a `ceras` file (similar name, yes I know...) that contains the information for any given cerata (it uses the latest upstream repo if available, and a secured https version of it if available, it also has checksums for tarball cerata (these checksums are only for tarballed sources and not for cerata resulting from the build process), also all licenses for all cerata are included (without exception) as this should help create a libre version of glaucus in the future).


## 0. Creating the `glaucus` user and group
Run the following commands as root (you can skip the first command if `/etc/login.def` contains `USERGROUPS_ENAB yes` which is the default behaviour): 

```shell
groupadd glaucus
useradd \
  -k /dev/null \
  -ms /bin/bash \
  glaucus
```

Now, also as root, give the newly created `glaucus` user a password and confirm it:

```shell
passwd glaucus
```

Next login as `glaucus`:
```shell
su - glaucus
```


## 1. Clone the `glaucus` Repository
Remember that you're supposed to clone glaucus as your home directory. To do that just make sure that glaucus's home folder is empty:
```shell
cd /home/glaucus && rm -frv *.*
```

Then clone glaucus:
```shell
git clone https://github.com/firasuke/glaucus .
```

Now simply logout and then relogin as glaucus to source the `.bashrc` and `.bash_profile` provided by the glaucus repo (it also comes with a `.vimrc` to make your life easier, if you're into `vim`).

After you've logged back in, double check that your `.bashrc` and `.bash_profile` are being sourced. Your main shell should be `bash` and you must ensure that `dash` is installed as all scripts are POSIX and run using `dash`.


## 2. Initialize
Now you need to populate your home directory (glaucus repo clone). Simply run the `initialize.sh` script in `scripts/other`:

```Shell
cd /home/glaucus && dash scripts/other/initialize.sh
```

And congratulations, you're one step closer to getting a 6M long beard xD


## 3. Getting all git submodules installed
Now you have to install all of the available git submodules, simply run:

```Shell
git submodule init && git submodule update
```

And find yourself a good book to read because this will take a lot of time, and space (around 12 GB for the git submodules alone).


## 4. Getting the rest of cerata sources installed
If you haven't realized already, not all cerata use git. Some are provided by their upstream sources as tarballs. Others use svn or mercurial.

But worry not as the `.gitignore` file is here to the rescue, as it includes the rest of the "non-git submodules". From the `.gitignore` (you can see what folders and tarballs I have excluded, and create them manually for now), I'll be providing commands needed to get the rest of the toolchain's sources fetched.

What we're lacking now for the toolchain's sources are `gcc`, `gmp` and `mpfr` sources. To get these run the following:
```Shell
cd /home/glaucus/cerata
```
```Shell
cd gcc && svn co https://gcc.gnu.org/svn/gcc/trunk
cd ..
```
```Shell
cd gmp && hg clone https://gmplib.org/repo/gmp
cd ..
```
```Shell
cd mpfr && svn co https://scm.gforge.inria.fr/anonscm/svn/mpfr/trunk
cd ..
```

And you should be good to go!


## 5. Building the cross-compilation toolchain
The first thing you'd want to do, is build the cross-compilation toolchain. This toolchain's job is only to build the native toolchain along with several chroot cerata; hence, it's sort of minimal:

```Shell
cd /home/glaucus
time dash scripts/cross/run.sh
```

Please report the time it took you to build cross, and the CPU you're using.


## 6. Building the native toolchain (where I'm at)
Here's where I'm currently stuck at. The native toolchain's job is glaucus' final toolchain intended to build everything for glaucus inside a chroot to ensure maximum host separation (only stage 1 GCC in this toolchain builds musl for this toolchain, but that's the only thing outside of the chroot that this toolchain does):

```Shell
cd /home/glaucus
time dash scripts/toolchain/run.sh
```

Please report the time it took you to build cross, and the CPU you're using.


## Notes
The way the build process works is that it rsyncs the initial sources of any cerata into `temporary`. Not only this helps keep the freshly cloned upstream repositories intact, it also helps immediately clean the sources in temporary from the `configure` and `make` results, simply by providing the `--delete` to rsync.

This should double the required space needed for you to store the sources, but it should really speed up the build process by quickly resetting cerata's sources with the `--delete` flag to rsync.

Any manual intervention in case anything fails should be done in temporary. For example, since the native toolchain isn't currently building correctly as there's a bug in stage 1 GCC, I'd normally `cd` into `/home/glaucus/temporary/builds/gcc_1` and then try to run `/home/glaucus/temporary/sources/gcc/configure` with all the different flags in `/home/glaucus/cerata/gcc/ceras/toolchain.ceras` provided to it, and start adding or removing to them until it builds properly. I usually do this to prevent a rebuilt of the toolchain as it would take more time to reach that same stage and apply my modification if I were to edit `/home/glaucus/cerata/gcc/toolchain.ceras` manually. But if you've got plenty of time, you can open the `toolchain.ceras` with vim and leave it open in a tab and slightly modify the flags passed to stage 1 GCC every build and hit `:w` (without closing vim as you'll be pressing `u` a lot to revert to the original flags once everything fails), then rerun `time dash /home/glaucus/scripts/toolchain/run.sh` in another tab and see if works (this takes longer to build than `cd` to the temporary gcc_1 build folder and modify the flags their directly, but is automated so there's that) (hopefully this makes sense...).

Everything is being logged in `logs`. Each execution of the `run` script creates a numbered folder in `logs` and logs stdout to `out.log` and stderr to `err.log`. This may confuse the timing of the log, but it helps preserve the entire log (this is written in POSIX). If you want to preserve the timing of the stderrs among your stdout, simply don't clear the terminal after the build process has ended.