# Requirements
- [Visual Studio (Community) 2022](https://visualstudio.microsoft.com/)
    * Including C++ "CMake tools for Windows"
- [Intel® Implicit SPMD Program Compiler](https://ispc.github.io/)

# Clone Embree repository

The easiest way is to do it directly from Visual Studio ("Clone a repository" under Get Started of the startup VS window).
Input the URL `https://github.com/embree/embree.git`

You can also do it manually using the git command line.
```
> git clone https://github.com/embree/embree.git
```

# Configure CMake Settings

When opening the project with Visual Studio, it will automatically detect CMake settings and try to build the CMake cache, but it will most probably fail. However this step will load the available variables from the existing `CMakeLists.txt`

From the "CMake Overview Pages" click on "Open CMake Settings editor", or alternatively right click over `CMakeSettings.json` and choose "Edit CMake Settings". Clone the existing configuration with the third button on the right of the red cross.

Configure the following settings:
- Configuration name=x86-Release
- Configuration type=RelWithDebInfo
- Toolset=msvc_x86
- In the section Cmake variables and cache:
  - EMBREE_MAX_ISA=AVX (or SSE2, SSE4.2 if you want to maintain compatibility with older CPUs).
  - EMBREE_ISPC_EXECUTABLE=\<path to your Intel compiler ispc.exe\>
  - EMBREE_TASKING_SYSTEM=PPL (unless you want to use TBB that requires a separate install and to redistribute the tbb DLLs)
- In the Advanced settings (you need to click on "Show advanced settings"
  - CMake generator=Visual Studio 17 2022


