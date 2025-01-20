Summary:
- [Creating an entity](#Creating-an-entity)
- [Removing an entity](#Removing-an-entity)
- [Best practice](#Best-practice)

------------------

## Creating an entity

``` c++
Rengine::ECS& createEntity(void)
{
    Rengine::ECS ecs;
    Rengine::Entity& entity = ecs.addEntity();  // Get a reference to an helper class

    std::cout << "Created entity #" << entity << std::endl;  // Print the entity id
    return entity;
}

```

## Removing an entity

``` cpp
bool removeEntity(Rengine::ECS& ecs, Rengine::Entity& entity)
{
    try {
        ecs.removeEntity(entity);
    } catch (Rengine::ECSExceptionEntityNotFound& e) {
        std::cerr << "Errror : " << e.what() << ". Entity was previously removed." << std::endl;
    }
}

```
Now that you now how to create an entity, learn how to create its components [here](https://github.com/Julian52575/R-Type/wiki/Using-components).

## Best practice

It's best to store the id instead of the reference using `int(entity)`.
