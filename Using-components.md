# Summary
- [Overview](#Overview)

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

         entity.setComponentsDestroyFunction(removeSpriteFromEntity);
    }
```
4. Create a function tto 









