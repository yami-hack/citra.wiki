An unofficial PKGBUILD of Citra is available for Arch Linux on the [AUR](https://aur.archlinux.org/packages/citra-git/).

### Dependencies:

You'll need to download and install the following to build Citra:

* [SDL2](https://www.libsdl.org/download-2.0.php)
 * Deb: `apt-get install sdl2` or `apt-get install libsdl2-2.0-0` or `apt-get install libsdl2-dev`
 * Arch: `pacman -S sdl2`
* [Qt](http://qt-project.org/downloads)
 * Deb: `apt-get install qtbase5-dev libqt5opengl5-dev` or `apt-get install libqt4-dev libqt4-opengl-dev`
 * Arch: `pacman -S qt5` or `pacman -S qt4`
* GCC v5+ (for C++14 support)
 * Deb: `apt-get install build-essential`
 * Arch: `pacman -S base-devel`
* [CMake](http://www.cmake.org/) 3.1+
 * Deb: `apt-get install cmake`
 * Arch: `pacman -S cmake`

### Cloning Citra in Git:

```
git clone --recursive https://github.com/citra-emu/citra
cd citra
```

The `--recursive` option automatically clones the required Git submodules too.

### Building Citra:

```
mkdir build && cd build
cmake ..
make
sudo make install (currently doesn't work, needs to be fixed)
```
Optionally, you can use "cmake -i .." to adjust various options (e.g. disable the Qt GUI).

### Building Citra (Optimized):

```
mkdir build && cd build
cmake .. -DCMAKE_BUILD_TYPE=Release
make
sudo make install (currently doesn't work, needs to be fixed)
```

### Building with debug symbols:

```
cmake .. -DCMAKE_BUILD_TYPE=RelWithDebInfo
make
```

### Running without installing:

```
cd data
../build/src/citra_qt/citra-qt
```

### Debugging:

```
cd data
gdb ../build/src/citra_qt/citra-qt
(gdb) run
<crash>
(gdb) bt
```