# Summary
- [Overview](#Overview)
- [Creating a component](#Creating-a-component)
    1. Creating the structure and class
    2. Adding it to the ECS
    3. Adding it to an entity
    4. Creating a system to use this component
    5. Calling this system

# Overwiew

What is a component ? It's a class / structure holding data for a single entity feature.     

# Creating a component

Let's first think of a feature we need to create: A sprite ! _we will use the Rengine::Graphics library to render it_     
That sprite component needs another component for rendering: A position !    
1. Let's create both :     

``` cpp
#include <rengine/RengineGraphics.hpp>
structure Position {
    Position(float x, float y)
    {
         this->x = x;
         this->y = y;
    }
    float x = 0.0f;
    float y = 0.0f;
};

class Sprite {
    Sprite(Rengine::Graphics::SpriteSpecs& specs)
    {
        this->_sprite = Rengine::Graphics::GraphicManagerSingle::get().createSprite(specs);  // create the sprite using the graphic manager
    }
    ~Sprite(void) = default;
    std::shared_ptr<Rengine::Graphcis::ASprite>& getSprite(void) const noexcept
    {
        return this->_sprite;
    }

    private:
        std::shared_ptr<Rengine::Graphics::ASprite> _sprite = nullptr;
}

```
2. Let's add them to the ecs:
``` cpp
    void addSpriteToEcs(Rengine::ECS& ecs)
    {
         ecs.registerComponent<Position>();
         ecs.registerComponent<Sprite>();
    }
```
3. And to an entity:
``` cpp
    void removeSpriteFromEntity(Rengine::Entity& entity)
    {
         entity.removeComponent<Position>();  // In a real use case, leaving the position for the other components to use is best
         entity.removeComponent<Sprite>();
    }

    void addSpriteToEntity(Rengine::Entity& entity, float x, float y, Rengine::Graphics::SpriteSpecs& specs)
    {
         entity.addComponent<Position>(x, y);
         entity.addComponent<Sprite>(specs);

         // The function passed as a parameter will be automatically called when the entity is destroyed in any context.
         // Destroying component is essential to avoid undefined behavior due to inheritance 
         entity.setComponentsDestroyFunction(removeSpriteFromEntity);
    }
```
4. Creating a system to use this component and bind it:

The system will be called one time for each of the entity that owns a Sprite component    
``` cpp
    // This function follows the standard parameter format for systems. You can add more parameters if you need.
    void renderSpriteSystem(Rengine::ESC& ecs, Sprite& spriteComponent, Rengine::Entity& entity)
    {
         Rengine::Graphics::GraphicManager& manager = Rengine::Graphics::GraphicManagerSingletone::get().getWindow();
         Position& position = entity.getComponent<Position>();  // will throw an exception that will be catch and ignore by the ECS
                                                                // if entity has no Position component.

         manager.addToRender(spriteComponent.getSprite(), {position.x, position.y});
    }

    void addSpriteFunctionToECS(Rengine::ECS& ecs)
    {
         ecs.setComponentFunction<Sprite>(renderSpriteSystem);  
         // You can add a function that needs more parameters like this :
         // Creating a std::function first is necessary for the compiler to resolve the template
         // std::function<void(Rengine::ECS&, Sprite&, Rengine::Entity&, float> fun = renderSpriteSystemWithFloat;
         // ecs.setComponentFunction<Sprite, float>(fun);
    }
```
5. Call this system:
``` cpp
    void runFrameExample(Rengine::ECS& ecs)
    {
        ecs.runComponentFunction<Sprite>();
        // Calling with another parameter
        // ecs.runComponentFunction<Sprite, float>(3.14f);
    }
```








