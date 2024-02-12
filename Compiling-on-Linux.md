This is a short guide to compiling Naikari on Linux systems.

# Dependencies
First install the Naikari dependencies. They should be fairly common on most systems. They are:

* OpenGL
* SDL 2
* SDL2_image
* libxml2
* freetype2
* libpng
* libwebp
* OpenAL
* libvorbis >= 1.2.2
* binutils
* intltool
* python3
* ninja

Building is faster if these are also available:

* Meson
* LuaJIT
* physfs
* SuiteSparse (cholmod, cxsparse)
* libunibreak

## Debian/Ubuntu

Install compile-time dependencies on Debian 10 or later, or Ubuntu 18.04
or later, with:

```sh
sudo apt install build-essential ninja-build autopoint intltool \
    python3-pip \
    libsdl2-dev libsdl2-image-dev libgl1-mesa-dev libxml2-dev \
    libfreetype6-dev libpng-dev libwebp-dev libopenal-dev libvorbis-dev \
    libfontconfig-dev  libluajit-5.1-dev libphysfs-dev \
    libunibreak-dev libsuitesparse-dev
sudo pip3 install meson
```

## Arch Linux

```sh
pacman -S --needed meson ninja sdl2 sdl2_image libxml2 freetype2 libpng \
    openal libvorbis libgl luajit suitesparse libunibreak physfs
```

## Fedora and Other RHEL-based Distributions
First make sure you have the build tools installed:

```sh
sudo dnf install meson ninja-build gcc 
```

Then, install the dependencies:

```sh
sudo dnf install binutils-devel fontconfig-devel freetype-devel libpng12-devel libxml2-devel \
    libvorbis-devel libwebp-devel luajit-devel openal-soft-devel physfs-devel SDL2-devel SDL2_image-devel   
```

## Compiling
First, clone the Git repository. Make sure to pull to submodules with:

```sh
git submodule init
git submodule update
```

If using Git, create the build directory with:

```sh
meson build
```

Move into the build directory with:

```sh
cd build
```

And proceed to compile with:

```sh
meson compile
```

If all went well you should see something like:

```
$ meson compile
Found runner: ['/usr/bin/ninja']
ninja: Entering directory `.'
[21/196] Generating gen-desktop-entry with a custom command
Creating new desktop-entry file 'io.github.naikari.Naikari.desktop' using data from 'io.github.naikari.Naikari.metainfo.xml'
[40/196] Generating ldoc with a custom command
reading configuration from ../docs/lua/config.ld
output written to /tmp/naikari/build/docs/lua
[196/196] Linking target naikari
```

Indicating the binary was built. Now you can run Naikari with:

```sh
./naikari.sh
```

Enjoy!