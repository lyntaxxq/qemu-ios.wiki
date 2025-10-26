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

Finally, compile QEMU.
```
make
```
**NOTE:** You can speed up the `make` command by passing the number of available CPU cores with the `-j` flag, e.g., use `make -j4` to compile using 4 CPU cores.
