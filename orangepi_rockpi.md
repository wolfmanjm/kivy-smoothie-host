If running a orangepi board that uses the POWERVR GPU or a MALI GPU you will
find that smoothie/kivy ends up using llvmpipe and hence is slow.

I have found that a work around (if the native drivers support the GPU via ES2), is to install 
[gl4es](https://github.com/ptitSeb/gl4es), and run that using ld library, then kivy will pick up that and use the ES2 drivers to run on the GPU.

This has been tested on a rock-4c-plus using a MALI GPU and an orangepi zero 3+ and orangepi 4 pro using the POWERVR gpu.

here are quick instructions on how to build and use the gl4es library....

* sudo apt install cmake libx11-dev
* git clone https://github.com/ptitSeb/gl4es.git
* cd gl4es
* mkdir build
* cd build
* cmake .. -DODROID=1 -DCMAKE_BUILD_TYPE=RelWithDebInfo
* make
* copy `gl4es/lib/libGL.so.1` to `/usr/lib/gl4es/` (mkdir /usr/lib/gl4es first)
* run smoopi with `export LD_LIBRARY_PATH=/usr/lib/gl4es/`  then `python main.py`

You should no longer see llvmpipe as the RENDERER and it will be a whole lot faster
