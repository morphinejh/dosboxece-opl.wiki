# Bash Script Example for Dependencies
The following is a simple bash script that should grab all the dependencies required to run the ***compiled binary*** release on a Debian.
- Test on Ubuntu x86_64 and Raspberry Pi 4

It assumes your Linux Distro has all the libraries available with the exception of `libmt32emu`.
- `libmt32emu` is compiled static in the binaries but the source and `libmt32emu.a` file is included.
```
#!/bin/bash
set -x
sudo apt install libsdl1.2debian libsdl-net1.2 libfluidsynth3 libieee1284-3
```

#### Make sure edit the `dosbox-ECE-OPL.conf` file to further configure dosbox!