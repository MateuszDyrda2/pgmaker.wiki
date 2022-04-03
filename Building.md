# pgmaker
---
## Building the project
## Windows
- clone the project
`git clone --recurse-submodules https://github.com/MateuszDyrda2/pgmaker.git`
- make sure you have all the dependencies installed:
    - [CMake](https://cmake.org/download/) (>= 3.21) 
    - [Qt6](https://www.qt.io/download)
    - [glm](https://github.com/g-truc/glm) 
    - [FFmpeg](https://www.ffmpeg.org/download.html) - make sure to download the version containing the shared libraries
    - [OpenAL](https://www.openal.org/downloads/)
    - [Boost](https://robots.uc3m.es/installation-guides/install-boost.html)
- Run CMake for the project:
    - using cmd:
        1. open the terminal in the project directory
        2. create a new directory for the build files: `mkdir build` `cd build`
        3. run CMake: `<path_to_cmake>cmake ..`
        4. open the generated Visual Studio solution or build using: `cmake --build ..`
    - using Visual Studio:
        1. open Visual Studio in the project directory and it should detect the CMakeLists.txt file and initialize the project for you
    - using QtCreator:
        1. in QtCreator choose open project and select the top CMakeLists.txt file available
## Linux:
- clone the project:
`git clone --resurse-submodules https://github.com/MateuszDyrda2/pgmaker.git`
- get dependencies:
    1. ubuntu: `$ sudo apt-get install cmake libglm-dev ffmpeg libopenal-dev libboost-all-dev`
    2. arch: `$ sudo pacman -S cmake glm ffmpeg openal qt6-base boost`
- run cmake for the project:
`$ mkdir build; cd build; cmake ..`
- build project:
`$ make`
## Known issues
1. Can't find ffmpeg libraries:
    1. Make sure the installed version has a `lib/` directory and if not download the version with shared libraries.
    2. Try placing ffmpeg in C:\ffmpeg or set the path when running cmake `cmake -DFFMPEG_DIRECTORY=<path_to_ffmpeg> ..`


