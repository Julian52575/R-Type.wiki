- [Overview](#Overview) 
- [Step-by-step](#Step-by-step) 
    - [Setting up the Rengine](#Setting-up-the-Rengine)
    - [Displaying the player](#Display-player)
    - [Manage user inputs](#User-input)
- [Configuration json](#json)
- [Code](#Code)
- [Result](#Result)
-------------

## Overview
The main class of the rengine is `Rengine::Rengine`.     
Rengine host some sub-classes from the `System` namespace. 
In this tutorial, we will create a player entity that shoots fireball when the user press space. 
We use the sfml library and its sf::Clock to compute the [delta time](https://en.wikipedia.org/wiki/Delta_timing). 

## Step-by-step

### Setting up the Rengine
We declare a `Rengine::Rengine` variable, create a player entity with the `EntityMaker` and set up its parameters with the `EntityManager` and  `player.json`.

```
static void addEntities(Rengine::Rengine& rengine)
{
    EntityMaker& maker = rengine.getEntityMaker();
    EntityManager& manager = rengine.getEntityManager();

    Entity& e = manager.createEntity();
    maker.parseJson(e, "player.json");
}
int main(void)
{
    sf::Clock clock;
    Rengine::Rengine rengine;
    System::Render& render = rengine.getRender();

    addEntities(rengine);
    while (render.isOpen()) {
        float deltaTime = clock.restart().asSeconds();

        runFrame(rengine, deltaTime);
    }
    return 0;
}
```
### Display player
We need to update the `System::movement`, `System::Animation`, `System::CameraFollow` and the `System::Render` classes. 
```
static void displayEntities(Rengine::Rengine& rengine, float deltaTime)
{
    EntityMaker& maker = rengine.getEntityMaker();
    System::movement& movement = rengine.getMovement();
    System::Animation& animation = rengine.getAnimation();
    System::CameraFollow& cameraFollow = rengine.getCameraFollow();
    System::Render& render = rengine.getRender();

    movement.update(maker.pos, maker.velo, deltaTime);
    animation.update(maker.animation, maker.sprite, deltaTime);
    cameraFollow.update(maker.pos, maker.camera, render.getWindow());
    render.update(maker.pos, maker.sprite,
        maker.parallax, maker.text, maker.hitbox);
}
```


### User input
We make use of the `update` and the `shoot` method from the `System::KeyBoardInput` class. 
We code a lambda prototyped `void lambda(float, float)` for managing the player input. 
```
static void processInput(Rengine::Rengine& rengine, float deltaTime)
{
    System::Render& render = rengine.getRender();
    System::KeyBoardInput& input = rengine.getKeyBoardInput();
    EntityMaker& maker = rengine.getEntityMaker();

    render.processEvents();
    input.update(maker.controllable, maker.velo);
    input.shoot(maker.controllable, maker.pos, maker.attack, deltaTime,
        std::function<void(float, float)>([&rengine](float x, float y) {
            EntityMaker& maker = rengine.getEntityMaker();
            Entity &projectile = rengine.makeEntity(PROJECTILE".json");

            maker.UpdatePosition(projectile, x + 35, y + 15);
        })
    );
}
```
## Json
Here is the `player.json` used in this example:    
_Note: The `animations` and `hitbox` fields are set to match our `player.png` sprite._ 
```
{
    "controllable": true,
    "position": {
        "x": 0,
        "y": 0
    },
    "velocity": {
        "x": 100,
        "y": 100
    },
    "attack": {
        "damage": 10,
        "cooldown": 0.5
    },
    "sprite": {
        "path": "player.png",
        "origin": {
            "x": 80,
            "y": 143.5
        }
    },
    "animations": {
        "frameRect": {
            "x": 0,
            "y": 0,
            "width": 160,
            "height": 287
        },
        "frameCount": 9,
        "frameDuration": 0.08
    },
    "group": ["player"],
    "hitbox": {
        "size": {
            "x": 70,
            "y": 30
        },
        "offset": {
            "x": -30,
            "y": 0
        }
    }
}
```
## Code
```
#include <SFML/System/Clock.hpp>
#include <functional>
#include <rengine/Rengine.hpp>

#define PROJECTILE "projectile"
#define PLAYER "player"

static void processInput(Rengine::Rengine& rengine, float deltaTime)
{
    System::Render& render = rengine.getRender();
    System::KeyBoardInput& input = rengine.getKeyBoardInput();
    EntityMaker& maker = rengine.getEntityMaker();

    render.processEvents();
    input.update(maker.controllable, maker.velo);
    input.shoot(maker.controllable, maker.pos, maker.attack, deltaTime,
        std::function<void(float, float)>([&rengine](float x, float y) {
            EntityMaker& maker = rengine.getEntityMaker();
            Entity &projectile = rengine.makeEntity(PROJECTILE".json");

            maker.UpdatePosition(projectile, x + 35, y + 15);
        })
    );
}
static void displayEntities(Rengine::Rengine& rengine, float deltaTime)
{
    EntityMaker& maker = rengine.getEntityMaker();
    System::movement& movement = rengine.getMovement();
    System::Animation& animation = rengine.getAnimation();
    System::CameraFollow& cameraFollow = rengine.getCameraFollow();
    System::Render& render = rengine.getRender();

    movement.update(maker.pos, maker.velo, deltaTime);
    animation.update(maker.animation, maker.sprite, deltaTime);
    cameraFollow.update(maker.pos, maker.camera, render.getWindow());
    render.update(maker.pos, maker.sprite,
        maker.parallax, maker.text, maker.hitbox);
}
static void runFrame(Rengine::Rengine& rengine, float deltaTime)
{
    processInput(rengine, deltaTime);
    displayEntities(rengine, deltaTime);
}
// Setup
static void addEntities(Rengine::Rengine& rengine)
{
    EntityMaker& maker = rengine.getEntityMaker();
    EntityManager& manager = rengine.getEntityManager();

    Entity& e = manager.createEntity();
    maker.parseJson(e, PLAYER".json");
}
int main(void)
{
    sf::Clock clock;
    Rengine::Rengine rengine;
    System::Render& render = rengine.getRender();

    addEntities(rengine);
    while (render.isOpen()) {
        float deltaTime = clock.restart().asSeconds();

        runFrame(rengine, deltaTime);
    }
    return 0;
}
```
## Result

![Incredible shooter game in rengine !](https://github.com/Julian52575/R-Type/blob/game_engine-dev/doc/wikiExample.png)

