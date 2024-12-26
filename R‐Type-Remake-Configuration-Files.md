- [Overview](#Overview)
- [Attack](#Attack)
- [Entities](#Entities)
- [Levels](#Levels)

-------
# Overview 
All configuration are json files.    
We are using the `nlohmann/json.hpp` lib to parse them.    
All time are noted in seconds.    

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
Machin machin


# Levels 
machin machin
