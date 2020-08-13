## Prerequisites

Install essential packages with [Homebrew](https://brew.sh/):

```bash
brew install cmake openssl gstreamer gst-plugins-base gst-plugins-good gst-plugins-bad gst-plugins-ugly gst-libav
```

## Building

First, download sources from GitHub:

```bash
git clone https://github.com/wegank/ludimus.git
cd ludimus
```

Then, set environment variables:

```bash
export LDFLAGS="-L/usr/local/opt/openssl@1.1/lib"
export CPPFLAGS="-I/usr/local/opt/openssl@1.1/include"
export PKG_CONFIG_PATH="/usr/local/opt/openssl@1.1/lib/pkgconfig"
```

Finally, build Ludimus:

```bash
mkdir build
cd build
cmake ..
make
```

## Running

```bash
./ludimus
```
