### Minimal Dependencies
On Windows, all library dependencies are automatically included within the "externals" folder or can be downloaded on-demand. To build Citra, you simply need to install:

* **[Visual Studio 2015 Community](https://www.visualstudio.com/products/visual-studio-community-vs)** - **Make sure to select C++ support in the installer**.
* **[CMake](http://www.cmake.org/cmake/resources/software.html)** - Used to generate Visual Studio project files.
![2](http://i.imgur.com/JEabR4V.png?2)
* **Git** - We recommend [msysgit](http://msysgit.github.io/).
![3](http://i.imgur.com/3LkRNEb.png?1)
* While installing Git Bash, you should tell it to include Git in your system path. (Choose the "Use Git from the Windows Command Prompt" option.) If you missed that, don't worry, you'll just have to manually tell CMake where your git.exe is, since it's used to include version info into the built executable.
![4](http://i.imgur.com/5ojSaQm.png?2)


### Cloning Citra in Git:

```
git clone --recursive https://github.com/citra-emu/citra.git
cd citra
```
![9](http://i.imgur.com/pEugYrc.png?2)

NOTE: Citra by default downloads to C:\Users\<user-name>\citra

### Building
* Open cmake-gui and point it to the Citra directory. Default:C:\Users\<user name>\citra
![10](http://i.imgur.com/hYD7Uho.png?2)
  * For the build directory, use a `build/` subdirectory inside the source directory or some other directory of your choice. (Tell CMake to create it.)

![11](http://i.imgur.com/mwes5AV.png?1)

  * Click the "Configure" button and choose "Visual Studio 14 2015 Win64".
  * When CMake gives you an error, find the CITRA_USE_BUNDLED_SDL2 and CITRA_USE_BUNDLED_QT options on the list and check their respective checkboxes. Click configure again. CMake will now download the required libraries.

![13](http://i.imgur.com/scH2BrY.png?2)

  * Click "Generate" to create the project files.

![14](http://i.imgur.com/jzWqzgv.png?2)

* Open the solution file citra.sln in Visual Studio 2015

![15](http://i.imgur.com/xJdyzF0.png?2)

  * Depending on which frontend (SDL2 or Qt) you want to build or run, select "citra" or "citra-qt" in the Solution Explorer, right-click and "Set as StartUp Project".

![16](http://i.imgur.com/0TDnsud.png?2)

![17](http://i.imgur.com/tgL92rk.png?2)

  * Press F5 or select Build → Rebuild Solution in the menu.

![18](http://i.imgur.com/x30ZhtE.png?2)

* NOTE: Please refer to [Common Issues](https://github.com/citra-emu/citra/wiki/Common-Issues) if any errors. If you did not find a solution feel free to ask us in the IRC channel: #citra @ [Freenode](https://webchat.freenode.net/).