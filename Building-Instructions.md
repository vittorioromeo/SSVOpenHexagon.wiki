Below are the given instructions for people who are looking to manually build the game, whether their OS is not supported yet by CI or they are planning on contributing to the project. 

MacOS Building Instructions coming soon.

## Table of Contents
*   [Building on Windows](#building-on-windows)
*   [Building on Linux](#building-on-linux)
    *   [Arch User Repository](#arch-user-repository)
    *   [Building it yourself](#building-it-yourself)
*   [Backup build instructions](#backup-build-instructions)

## Building on Windows
For Windows, you will be using the MSYS2 environment. Previously we have used nuwen.net's library, but those files are outdated and is not being maintained.

1. Install the [MSYS2](https://www.msys2.org/) environment.

2. Open MSYS2's `MSYS` shell.

3. Check to ensure everything is up to date with `pacman -Syu`. You may have to do this multiple times.  

	a. Get the essential developer packages if you don't already have them: `pacman -S --needed base-devel mingw-w64-x86_64-toolchain`

4. Get git and MinGW Cmake by typing `pacman -S git mingw-w64-x86_64-cmake`

	a. If you want to use Clang instead of GCC to compile, get the Clang libraries by typing `pacman -S mingw-w64-x86_64-llvm mingw-w64-x86_64-clang`

5. Clone the git with the command `git clone --recurse-submodules --remote-submodules https://github.com/SuperV1234/SSVOpenHexagon.git`

6. Close the `MSYS` shell and open up the `MINGW64` variant of the shell.

6. Navigate to the `build` directory of the cloned repository

7. Generate the makefiles under the MinGW generator: `cmake .. -G"MinGW Makefiles"`  

	a. If you are compiling with Clang add `-DCMAKE_CXX_COMPILER="clang++"`

8. Run `cmake --build .`  

	a. If you get errors on LuaJIT (especially math functions), redo step 7 and try again.

9. Run the `copyArtifacts.bash` script and supply a path to your `msys64` folder.

10. (Optional) Download assets:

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
    - ```-r, --run```: Runs the game after build completion.
    - ```-d, --debug```: Runs and debugs the game after build completion.
    - ```-v, --valgrind```: Valgrinds the game after build completion.
    - ```-g, --regenerate-cmake```: Regenerates CMake files in build folder to match current OS. (This is automatic, but can be done manually if needed.)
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

3. Run the Makefiles by executing ``make``.

    a. If you're confident that your computer can handle a workload, feel free to add the flag ``-jN``, with N being an integer of CPU threads you want to dedicate to compiling.

    b. Start here if you ever make changes to an existing C++ file. If you make or delete a new C++ file, start from step 2.

4. Copy the compiled files with ``sudo make install``