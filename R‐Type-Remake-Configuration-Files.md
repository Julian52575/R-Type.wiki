- [Overview](#Overview)
- [Image](#Image)
- [Attack](#Attack)
- [Entities](#Entities)
- [Levels](#Levels)

-------
# Overview 
All configuration are json files.    
We are using the `nlohmann/json.hpp` lib to parse them.    
The parsing classes can be found in `src/Config/`
All time are noted in seconds.    

# Image
``` json
{
   "image":{
      "texturePath":"assets/images/playerDefault.png",
      "origin":{
         "x":16,
         "y":9
      },
      "scale":{
         "x":3.6,
         "y":3.6
      },
      "animations":{
         "frameRect":{
            "x":0,
            "y":0,
            "width":32,
            "height":17
         },
         "frameCount":3,
         "frameDuration":0.6,
         "frameDisplacement": {
            "x":32,
            "y":0
         }
      }
   }
}
```

# Attack 
Here are 2 examples of attack configuration: 
``` json
{
    "attack": {
        "type": "buff",
        "cooldown": 1.5,
        "buffs": [
            {
                "type": "attack",
                "value": 1.5,
                "duration": 3.0
            },
            {
                "type": "speed",
                "value": 2.0,
                "duration": 1.0
            },
            {
                "type": "hpHeal",
                "value": 100
            },
            {
                "type": "hpHealTime",
                "value": 5,
                "duration": 1.5
            },
            {
                "type": "defense",
                "value": 1.5,
                "duration": 1.5
            }
        ]
    }
}
```
``` json
{
    "attack": {
        "type": "shoot",
        "cooldown": 0.5,
        "missiles": [
            {
                "json": "entities/missiles1.json",
                "offset": {
                    "x": 10, "y": 12
                },
                "velocity": {
                    "x": 10, "y": 0
                }
            }
        ]
    }
}
```
And an explanation:    
`attack`:  The main field.    
`type`: The type of attack, either `shoot` or `buff`.    
`missiles`: An array of configuration of the missiles to be shot, these missiles are [entities](#Entities) just like the player.    
`buffs`: An array of configuration of the buffs to be applied.     

# Entities 
``` json
{
    "entity": {
        "sprite": "assets/images/playerDefault.json",
        "hitbox": {
            "size": {
                "x": 35, "y": 20
            },
            "offset": {
                "x": 0, "y": 0
            }
        },
        "stats": {
            "hp": 17,
            "attack": 18,
            "defense": 19,
            "speedY": 1,
            "speedX": 1,
            "acceleration": 100,
            "enemyColisionDamage": 23
        },
        "characteristics": {
            "enemyDamageOnColision": true,
            "damagedOnColision": true,
            "persistsOffScreen": false
        },
        "attacks": {
            "shoot1": "assets/attacks/defaultShoot1.json",
            "shoot2": "assets/attacks/defaultShoot2.json",
            "shoot3": "assets/attacks/defaultShoot3.json"
        }
    }
}

```


# Levels 
``` json
{
    "level": {
        "scenes": [
            {
                "background": [
                    "assets/images/space_background.json"
                ],
                "scrollingSpeed": 15.15,
                "enemies": [
                    {
                        "json": "assets/entities/skeletonDragon.json",
                        "x": 1500,
                        "y": 540
                    },
                    {
                        "json": "assets/entities/skeletonDragon.json",
                        "x": 900,
                        "y": 300
                    }
                ],
                "endCondition": "time",
                "endConditionTime": 10.0
            },
            {
                "background": [
                    "assets/images/space_background.json",
                    "assets/images/space_background.json"
                ],
                "scrollingSpeed": 30.30,
                "enemies": [
                    {
                        "json": "assets/entities/skeletonDragon.json",
                        "x": 1000,
                        "y": 540
                    },
                    {
                        "json": "assets/entities/skeletonDragon.json",
                        "x": 700,
                        "y": 500
                    },
                    {
                        "json": "assets/entities/skeletonDragon.json",
                        "x": 450,
                        "y": 100,
                        "boss": true
                    }
                ],
                "endCondition": "bossDefeat"
            }
        ]
    }
}
```
