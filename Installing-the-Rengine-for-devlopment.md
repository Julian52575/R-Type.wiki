1. Install the dependencies:
- git
- pip
- cmake
- conan
- python
- g++ (Check [this](https://phoenixnap.com/kb/install-gcc-windows) for windows)
- ~~MSBuild (for windows only). See the build tool section [here](https://visualstudio.microsoft.com/fr/downloads/)~~.
- Ninja (for windows only). (installing with choco is the easiest way)


2. Go to the `game_engine-release` branch.
3. This step varies on your operating system:
    - _For linux users_, run `install.sh`.
    - _For windows users_ : 
        1. Consider your life choices and installing a linux.
        2. I mean it, for real
        4. Make sure your conan profile uses g++ like so:
        ```
        [settings]
        os=Windows
        arch=x86_64
        compiler=gcc
        compiler.version=12  # Match your GCC version
        compiler.libcxx=libstdc++
        build_type=Release
        ```
        3. Run `install.ps1`
4. Enjoy ! You can now link the `librengine` and include the `<Rengine/Rengine.hpp>` header !

