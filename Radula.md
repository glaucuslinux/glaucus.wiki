# Radula

Radula is glaucus' cerata manager.

It still lacks the basic functionality of a package manager, and it's written currently in POSIX shell and only used for adding new cerata templates to glaucus source.

# TODO

Radula should eventually:
1. be written entirely in C
2. list all cerata information:
    * `name`
    * `version`
    * `release`
    * `arch`
    * `url`
    * `checksum`
    * `cyst`
    * `description`
    * `cluster`
    * `license`

3. update both binary and source cerata from main git repo (would then require to provide binaries for all cerata)
4. resolve dependencies
5. detect orphans
6. (optional) detect non-libre cerata for the albino version of glaucus, to quickly detect tainted cerata
7. uninstall cerata (`tar`)
8. detect corrupt cerata (`tar` and `sha512sum`)
9. detect conflicts for some cerata (very few cerata have conflicts like `pkgconf` and `pkg-config`)