This page provides a short setup guide for building and running the Riyada Flutter application on a Raspberry Pi using flutter-pi.

# Getting Started
## 1. Prerequisites
* On Windows (Build Machine using WSL-Debian):
> * WSL with Debian installed
> * Git
> * Flutter SDK (matching Pi engine version)
> * Dart SDK (included with Flutter)

* On Raspberry Pi (Target Device):
> * Raspberry Pi OS 32-bit
> * Fake KMS graphics enabled
> * flutter-pi installed
> * ARM (32-bit) Flutter engine binaries

## 2. Build Setup (WSL – Debian)
Install required tools:
```sudo apt update
sudo apt install -y git curl unzip xz-utils zip rsync
```

Clone the matching Flutter version:
```
mkdir -p ~/dev
cd ~/dev
git clone https://github.com/flutter/flutter.git flutter-for-pi
cd flutter-for-pi
git checkout c29809135135e262a912cf583b2c90deb9ded610
./bin/flutter precache
```

Copy your project from Windows:
```
cd ~/dev
cp -r "/mnt/d/Personal Projects/riyada_frontend" riyada_pi
cd riyada_pi
../flutter-for-pi/bin/flutter pub get
```

Build Flutter bundle:
```
../flutter-for-pi/bin/flutter build bundle --no-tree-shake-icons
```

The generated files will appear under:
```
build/flutter_assets/
kernel_blob.bin
```

## 3. Raspberry Pi Setup
Install required dependencies:
```
sudo usermod -a -G render $USER
sudo apt install -y libgl1-mesa-dev libgles2-mesa-dev libegl-mesa0 \
                    libdrm-dev libgbm-dev libsystemd-dev libinput-dev \
                    libudev-dev libxkbcommon-dev fontconfig ttf-mscorefonts-installer
sudo fc-cache
```

Clone engine binaries:
```
mkdir -p ~/flutter-pi
cd ~/flutter-pi
git clone --depth 1 https://github.com/ardera/flutter-engine-binaries-for-arm engine-binaries
```

Install ARM (32-bit) engine binaries:
```
cd ~/flutter-pi/engine-binaries/arm
sudo cp libflutter_engine.so.* /usr/lib/arm-linux-gnueabihf/
sudo ln -sf /usr/lib/arm-linux-gnueabihf/libflutter_engine.so.debug /usr/lib/arm-linux-gnueabihf/libflutter_engine.so
sudo cp icudtl.dat /usr/lib/arm-linux-gnueabihf/
sudo cp icudtl.dat /usr/lib/
```

Build flutter-pi:
```
cd ~/flutter-pi
mkdir build && cd build
cmake ..
make -j4
sudo make install
```

## 4. Deploy the App to Raspberry Pi
From WSL:
```
cd ~/dev/riyada_pi
scp -r build/flutter_assets mz@<PI_IP>:/home/mz/dev/riyada_pi/
scp build/flutter_assets/kernel_blob.bin mz@<PI_IP>:/home/mz/dev/riyada_pi/
```
Replace <PI_IP> with your Raspberry Pi’s IP address.

## 5. Run the App
On the Raspberry Pi console:
```
cd ~/dev/riyada_pi
flutter-pi .
```

## Notes

The app currently runs in debug mode using kernel_blob.bin, for real production performance, we need to build an AOT release snapshot (app.so) and run using flutter-pi --release.



