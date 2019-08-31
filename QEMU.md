# Binary glaucus
If you've already downloaded one of (currently) two provided glaucus img files, then all you need to do is:

1. login as your normal regular user (you know the one you're using to login your display manager or login manager, the one that has access to X, DISPLAY, GUI...)

2. Make sure `qemu` is installed and run the following:
```shell
qemu-system-x86_64 -hda glaucus-core.img
```