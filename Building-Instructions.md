## Building on Windows

1. Get [`nuwen.net`'s MinGW Distro](https://nuwen.net/mingw.html) and install it.

2. Get [CMake](https://cmake.org/download/) and install it.

3. Run `open_distro_window.bat` from your MinGW installation to open a shell. (Alternatively, you can do this in [Git Bash](https://gitforwindows.org/) if you have all the necessary libraries)

    * If you are using the command prompt, make sure that you are running bash by typing in `bash.exe`

4. Clone this repository with submodules:

    ```bash
    git clone --recurse-submodules --remote-submodules git://github.com/SuperV1234/SSVOpenHexagon.git
    cd SSVOpenHexagon
    ```

    **Note:** Not all `git` versions can recognize `--remote-submodules`. If you are cloning this git simply just to compile, you can omit this and you'll be fine. Most IDEs and the MinGW library offered in step 1 should be able to recognize `--remote-submodules`

5. Execute the build script:

    ```bash
    sh ./build.sh
    ```

    List of arguments:
    - ```-r, --run```: Run the game after build completion.
    - ```-d, --debug```: Runs and debugs the game after build completion.
    - ```-g, --regenerate-cmake```: Regenerates CMake files in build folder to match current OS. This is automatic, but can be done manually if needed.
    - ```-jN```: Executes the `make` command using N threads. Default is 4.
    - ```--mingw-debug```: Sets `-DCMAKE_BUILD_TYPE=DEBUG` for the 'cmake' command."
    - ```--mingw-release```: Sets `-DCMAKE_BUILD_TYPE=RELEASE` for the 'cmake' command."
    - ```-h, --help```: Displays this help.

6. (Optional) Download assets:

    ```bash
    ./wget-assets.sh ./_RELEASE/
    ```

    *(or clone [SSVOpenHexagonAssets](https://github.com/SuperV1234/SSVOpenHexagonAssets))*

    **Note:** If this file is producing errors, make sure the file is using UNIX line endings and not Windows Line Endings. Bash recognizes files primarily with UNIX Line Endings.

## Building on Linux

### Arch User Repository

Users of Arch-based distros may use the unofficial AUR package [open-hexagon-git](https://aur.archlinux.org/packages/open-hexagon-git/).

### Building it yourself

(Tested on Linux Mint 20, Manjaro 20.0.3 and Ubuntu 20.04 LTS)

0. Install dependencies

    #### Debian-based
    ```bash
    sudo apt-get install git make cmake gcc g++
    ```
    On Debian-based distros, SFML relies on you to install [all the dependencies](https://www.sfml-dev.org/tutorials/2.5/compile-with-cmake.php) yourself, so execute the following command below to do so:

    ```bash
    sudo apt-get install libxrandr-dev libopengl-dev libudev-dev libfreetype-dev libopenal-dev libvorbis-dev libflac-dev
    ```

    Ensure you have the latest versions on all dependencies.

    **Tip:** If your distribution is not able to find ``libopengl-dev``, you can install two packages: ``libglm-dev`` and ``libglew-dev``. Install both of these and it should substitute for OpenGL.

    #### Arch-based
    ```bash
    sudo pacman -S git make cmake gcc sfml
    ```
    
1. Clone this repository with submodules:

    ```bash
    git clone --recurse-submodules --remote-submodules git://github.com/SuperV1234/SSVOpenHexagon.git
    cd SSVOpenHexagon
    ```

2. Execute the build script:

    ```bash
    ./build.sh
    ```

    List of arguments:
    - ```-r, --run```: Run the game after build completion.
    - ```-d, --debug```: Runs and debugs the game after build completion.
    - ```-v, --valgrind```: Valgrinds the game after build completion.
    - ```-g, --regenerate-cmake```: Regenerates CMake files in build folder to match current OS. This is automatic, but can be done manually if needed.
    - ```-jN```: Executes the `make` command using N threads. Default is 4.
    - ```-h, --help```: Displays this help.


3. (Optional) Download assets:

    ```bash
    ./wget-assets.sh ./_RELEASE/
    ```

    *(or clone [SSVOpenHexagonAssets](https://github.com/SuperV1234/SSVOpenHexagonAssets))*

## Backup build instructions 

In case the build script fails (or you are planning on modifying the source code), here are some backup instructions you can follow to accomplish the same results.

1. Navigate to the ``build`` folder in your ``SSVOpenHexagon`` directory.
2. Have CMake write the Makefiles by typing in the command ``cmake ..``

    a. Windows users, add in the flag ``-G"MinGW Makefiles"``
3. Run the Makefiles by executing ``make``.

    a. If you're confident that your computer can handle a workload, feel free to add the flag ``-jN``, with N being an integer of CPU threads you want to dedicate to compiling.

    b. Start here if you ever make changes to an existing C++ file. If you make or delete a new C++ file, start from step 2.
### Windows Users
4. Copy the compiled files to the ``_RELEASE`` folder with this series of bash commands. If you are using **cmd**, replace ``cp`` with ``copy`` and restructure the directories accordingly (or just use PowerShell).
```
cp ./_deps/sfml-build/lib/sfml-audio-2.dll ../_RELEASE
cp ./_deps/sfml-build/lib/sfml-graphics-2.dll ../_RELEASE
cp ./_deps/sfml-build/lib/sfml-network-2.dll ../_RELEASE
cp ./_deps/sfml-build/lib/sfml-system-2.dll ../_RELEASE
cp ./_deps/sfml-build/lib/sfml-window-2.dll ../_RELEASE
cp ./_deps/sfml-src/extlibs/bin/x64/openal32.dll ../_RELEASE
cp ./_deps/zlib-build/libzlib1.dll ../_RELEASE
cp ./OHWorkshopUploader.exe ../_RELEASE
cp ./SSVOpenHexagon.exe ../_RELEASE
```
### Linux Users
4. Copy the compiled files with ``sudo make install``