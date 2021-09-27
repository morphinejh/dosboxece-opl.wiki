# Bash Script for Dependencies
The following is a simple bash script that should grab all the dependencies required to run the ***compiled binary*** release on a Debian.
- Test on Ubuntu x86_64 and Raspberry Pi 4

It assumes your Linux Distro has all the libraries available with the exception of `libmt32emu` which is downloaded and built.
```
#!/bin/bash
set -x
cd ~/
sudo apt install libsdl1.2debian libfluidsynth2 binutils gcc g++ cmake
#Ensure you alter the Munt release to the newest version
#and change the appropriate file names below.
mkdir ~/src
cd src
wget https://github.com/munt/munt/archive/refs/tags/libmt32emu_2_5_3.tar.gz
tar -xvzf libmt32emu_2_5_3.tar.gz
mkdir ~/src/munt-libmt32emu_2_5_3/mt32emu/build
cd ~/src/munt-libmt32emu_2_5_3/mt32emu/build
cmake ..
make -j4
sudo make install
sudo ldconfig
```

#### Make sure edit the `dosbox-ECE-OPL.conf` file to further configure dosbox!