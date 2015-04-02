This is a very incomplete overview of useful information to get started with 3DS development. (Please add anything that's missing :)

### 3DS Hardware/Software
* [3DBrew](http://3dbrew.org/wiki/Main_Page) is probably the best resource for the 3DS hardware/software internals
* [ARM11 MPCore Reference Manual](http://infocenter.arm.com/help/index.jsp?topic=/com.arm.doc.ddi0360f/index.html)
* [ARM946E-S ™ Reference Manual](http://infocenter.arm.com/help/index.jsp?topic=/com.arm.doc.ddi0201d/index.html)

### Homebrew
Here are some early homebrew demos:
* [yeti3DS](https://github.com/smealum/yeti3DS) - A port of the open-source software renderer yeti3D engine
* [Smealum's GPU demo](https://github.com/smealum/ctrulib/tree/master/gpu) - A very simple demo that uses the PICA200 GPU
* [GameYob](https://github.com/Drenn1/GameYob) - A GameBoy/GBC emulator for the 3DS
* [blargSNES](https://github.com/StapleButter/blargSnes) - A SNES emulator for the 3DS
* [3DSCraft](https://github.com/smealum/3dscraft) - A Minecraft clone for the 3DS
* [ftPony](https://github.com/smealum/ftpony) - A FTP server for transferring files to the 3DS.

The above homebrew demos are all git repositories so you have to compile them from source in order to run them on Citra. If you want to immediately get started on development, the [Ninjhax Starter Kit](http://smealum.net/ninjhax/dl/starter.zip) provides some compatible homebrews (test ROMs).

Here are some tools useful for homebrew development:
* [devkitARM](http://devkitpro.org/wiki/Getting_Started/devkitARM) - This can also be used to build/debug homebrew
* [CTR User Library](https://github.com/smealum/ctrulib) - Library for writing usermode arm11 code for the 3DS
* [Aemstro](https://github.com/smealum/aemstro) - Set of tools used to disassemble and assemble shader code for DMP's MAESTRO shader extension used in the 3DS's PICA200 GPU
* [Error codes](https://gist.github.com/yuriks/715d3478168eb69a28fa) - This python script will (hopefully) decode any error codes you might encounter.
* [3DS Game Database](http://3ds.essh.co) - Contains data on all 3DS games, their title IDs, update versions, etc.