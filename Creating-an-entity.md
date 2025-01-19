# Creating an entity

``` c++
Rengine::ECS& createEntity(void)
{
    Rengine::ECS ecs;
    Rengine::Entity& entity = ecs.addEntity();  // Get a reference to an helper class

    std::cout << "Created entity #" << entity << std::endl;  // Print the entity id
    return entity;
}

```

# Removing an entity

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

