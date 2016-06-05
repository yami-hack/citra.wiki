# Welcome to the citra buildp wiki!
## Use TDM-GCC64 to build citra
Need some tools:
###TDM-GCC64
###cmake

###SDL2-devel-2.0.4-mingw.tar.gz

```
git clone --recursive -b buildp https://github.com/yami-hack/citra.git
mkdir build
cd build
cmake ../citra -G "MinGW Makefiles" \
  -DCMAKE_BUILD_TYPE=Release \
  -DCMAKE_C_COMPILER=x86_64-w64-mingw32-gcc   \
  -DCMAKE_CXX_COMPILER=x86_64-w64-mingw32-g++  \
  -DENABLE_QT=OFF  \
  -DCMAKE_RC_COMPILER=<TDM-GCC64>/bin/windres.exe \
  -DSDL2_PATH="<SDL2_PATH>" 
```
SDL2_PATH is SDL2-devel-2.0.4-mingw path
##There may be some problems
###microprofile.h  
  There are several mistakes.  
  
***
  926 lines1  
  `DWORD _stdcall ThreadTrampoline(void* pFunc)` -> `DWORD __stdcall ThreadTrampoline(void* pFunc)`  
***
  in 929 lines  
  `MicroProfileThreadFunc F = (MicroProfileThreadFunc)pFunc;`  
  `return (uint32_t)F(0);`  
  ->  
  `MicroProfileThreadFunc F = (MicroProfileThreadFunc)pFunc;`  
  `void *ret = F(0);`  
  `return *(uint32_t*)&ret;`  
***
  in 934  
  `*pThread = CreateThread(0, 0, ThreadTrampoline, Func, 0, 0);` ->  
  `*pThread = CreateThread(0, 0, ThreadTrampoline, (LPVOID)Func, 0, 0);`  
   These codes are external
***
##There are still a few mistakes
  Mainly CMakeLists.txt problem
