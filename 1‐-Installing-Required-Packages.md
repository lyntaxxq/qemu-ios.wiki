## **About this page**
This page explains preparing to build and installing the required packages for your OS.

## **Getting the source code**
```
git clone https://github.com/devos50/qemu-ios.git
cd qemu-ios
```
Now you can install required packages for your OS.
In macOS you need to install brew package manager first.

```
# On MacOS
brew install glib ninja pixman pkg-config sdl2 openssl@3

# On Linux (Debian-based)
sudo apt install make ninja-build pkg-config libssl-dev libsdl2-dev libpixman-1-dev libpixman-1-0 libglib2.0-dev

# On Linux (Arch-based)
sudo pacman -S --needed make ninja pkgconf openssl sdl2 pixman glib2
```

And now you can create build directory then configure it.
```
mkdir build
cd build
```

Configure the build directory
```
On Linux:
../configure --enable-sdl --disable-cocoa --target-list=arm-softmmu --disable-capstone --disable-slirp --extra-cflags=-I/usr/include/openssl --extra-ldflags='-lcrypto' --disable-werror --enable-pie

On Intel Macs:
../configure --target-list=arm-softmmu --extra-cflags=-I/usr/local/opt/openssl@3/include --extra-ldflags='-L/usr/local/opt/openssl@3/lib -lcrypto'

On Apple Silicon Macs:
../configure --enable-sdl --target-list=arm-softmmu --disable-capstone --disable-pie --disable-slirp --extra-cflags=-I/opt/homebrew/opt/openssl@3/include --extra-ldflags='-L/opt/homebrew/opt/openssl@3/lib -lcrypto'
```

Finally, compile QEMU.
```
make
```
**NOTE:** You can speed up the `make` command by passing the number of available CPU cores with the `-j` flag, e.g., use `make -j4` to compile using 4 CPU cores.
