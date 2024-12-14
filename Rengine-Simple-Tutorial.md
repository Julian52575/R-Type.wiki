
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