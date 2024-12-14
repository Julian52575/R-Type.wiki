Summary:
- [Misc](#Misc)
- [Overview](#Overview)
- [Configuring](#Configuring)
    - [Configuring an entity](#Configuring-an-entity)
    - [Configuring a level](#Configuring-a-level)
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

### Configuring an entity
``` json
{
    "sprite": {
        "path": "assets/images/player.png",
        "scale": {
            "x": 1.0,
            "y": 1.0
        },
        "origin": {
            "x": 0,
            "y": 0
        }
    },
    "position": {
        "x": 0,
        "y": 0
    },
    "velocity": {
        "x": 5,
        "y": 0
    },
    "animations": {
        "frameRect": {
            "x": 0,
            "y": 0,
            "width": 160,
            "height": 287
        },
        "frameCount": 9,
        "frameDuration": 0.1
    },
    "hitbox": {
        "size": {
            "x": 80,
            "y": 40
        },
        "offset": {
            "x": -40,
            "y": -5
        }
    }
}
```
#### `assets/entities/entities.json` 

The `assets/entities/entities.json` file maps a configurationId to the configurationPath to ease communication with the server.     
Example line: `"2": "entities/player.json"`

### Configuring a level

``` json
{
	"entities": [
		{"position": {"x": 820, "y": 261}, "entity": "entities/dragon_noir.json", "spawntime": 1},
		{"position": {"x": 820, "y": 316}, "entity": "entities/dragon_rouge.json", "spawntime": 1},
		{"position": {"x": 820, "y": 267}, "entity": "entities/dragon_noir.json", "spawntime": 1},
		{"position": {"x": 820, "y": 71}, "entity": "entities/dragon_noir.json", "spawntime": 2},
		{"position": {"x": 820, "y": 369}, "entity": "entities/dragon_noir.json", "spawntime": 5}
	]
}
```

## Creating a release build 
### Dependencies 
- CMake
- Conan
- [Wix toolset for windows](https://wixtoolset.org/docs/intro/)
### Tutorial
Go to the `installer` branch and run either `compile.sh` or `compile.ps1` depending on the desired OS target. 

## Client-Server communication RFC
Find the RFC [here](https://github.com/Julian52575/R-Type/wiki/R%E2%80%90Type-Remake-Client%E2%80%90Server-Communication-RFC).
