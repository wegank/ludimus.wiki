## Prerequisites

To build Ludimus, install essential packages:

```bash
sudo apt install git cmake libssl-dev libplist-dev libavahi-compat-libdnssd-dev libgstreamer1.0-dev libgstreamer-plugins-base1.0-dev gstreamer1.0-plugins-base gstreamer1.0-plugins-good gstreamer1.0-plugins-bad gstreamer1.0-plugins-ugly gstreamer1.0-libav gstreamer1.0-vaapi
```

Additionally, to run Ludimus:

```bash
sudo apt install gstreamer1.0-doc gstreamer1.0-tools gstreamer1.0-x gstreamer1.0-alsa gstreamer1.0-gl gstreamer1.0-gtk3 gstreamer1.0-qt5 gstreamer1.0-pulseaudio
```

## Building

First, download sources from GitHub:

```bash
git clone https://github.com/wegank/ludimus.git
cd ludimus
```

Then, build Ludimus:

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
