## Prerequisites

To build Ludimus, install essential packages in [MSYS2](https://www.msys2.org/):

```bash
pacman -S mingw-w64-x86_64-toolchain git mingw-w64-x86_64-cmake mingw-w64-x86_64-openssl mingw-w64-x86_64-libplist mingw-w64-x86_64-gstreamer mingw-w64-x86_64-gst-plugins-base mingw-w64-x86_64-gst-plugins-good mingw-w64-x86_64-gst-plugins-bad mingw-w64-x86_64-gst-plugins-ugly mingw-w64-x86_64-gst-libav
```

To run Ludimus without MSYS2:

- Install [GStreamer runtime](https://gstreamer.freedesktop.org/download/).
  - In the installer, select all the features.
  - Then, add ```%GSTREAMER_1_0_ROOT_X86_64%\bin``` to PATH.
- Install [Bonjour](https://support.apple.com/kb/dl999).

## Building

First, download sources from GitHub:

```bash
git clone https://github.com/wegank/ludimus.git
cd ludimus
```

Then, build Ludimus in MSYS2 MinGW 64-bit:

```bash
mkdir build
cd build
cmake .. -G "MinGW Makefiles"
mingw32-make
```

## Running

Double-click on ```ludimus.exe```.
