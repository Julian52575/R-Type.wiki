Summary:
- [Misc](#Misc)
- [Overview](#Overview)
- [Configuring](#Configuring)
- [Creating a release build](#Creating-a-release-build)
- [Client-Server communication RFC](#Client-Server-communication-RFC)

--------------
# R-Type Remake
## Misc
- Dev branches: `rtype_game-dev`, `rtype_server-dev`
 
## Overview
The R-Type remake uses the rengine. It is a multiplayer online game. 
Each entity has a configuration based on this template:

## Configuring
See the configuration guide [here](https://github.com/Julian52575/R-Type/wiki/R%E2%80%90Type-Remake-Configuration-Files).

## Creating a release build 
### Dependencies 
- CMake
- Conan
- [Wix toolset for windows](https://wixtoolset.org/docs/intro/)
- MSVC for windows
### Tutorial
Go to the `installer` branch and run either `compile.sh` or `compile.ps1` depending on the desired OS target. 

## Client-Server communication RFC
Find the RFC [here](https://github.com/Julian52575/R-Type/wiki/R%E2%80%90Type-Remake-Client%E2%80%90Server-Communication-RFC).
