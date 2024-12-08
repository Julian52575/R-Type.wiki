1. Install the dependencies:
- git
- pip
- cmake
- conan
- g++
- MSBuild (for windows only). See the build tool section [here](https://visualstudio.microsoft.com/fr/downloads/).
2. Go to the `game_engine-release` branch.
3. This step varies on your operating system:
    - _For linux users_, run `install.sh`.
    - _For windows users_ : 
        1. Consider your life choice and installing a linux.
        2. Run `install.ps1`
4. Enjoy ! You can now link the `librengine` and include the `<Rengine/Rengine.hpp>` header !