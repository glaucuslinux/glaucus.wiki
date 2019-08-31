# Binary Cerata
If you don't want to go through the hassle of building the system from source, or perhaps you don't have enough space (building from source requires at least 30 GB of free space), then binary glaucus and binary cerata are what you want.

Binary glaucus currently comes in two flavors:
1. core
2. extra

# Building from Source
## Things to Keep in Mind
* Building all glaucus cerata from source requires at least 30GB of free space
* Uses the latest and greatest upstream sources with minor to no changes (closest to upstream as possible)
* The build process is inspired from LFS, CLFS and ALFS
* The build process is entirely automated

## 0. Creating the `glaucus` user and group
Run the following commands as root (you can skip the first command if `/etc/login.def` contains `USERGROUPS_ENAB yes` which is the default behaviour): 

```shell
groupadd glaucus
useradd -k /dev/null -ms /bin/bash glaucus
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
```shell
git clone https://github.com/firasuke/glaucus
```