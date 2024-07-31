## Creating a game class

To get started with `magique` after you set up everything you need to create a game.

To do that include: `#include <magique/core/Game.h>`
In a new header file create your own game class and subclass the magique::Game.
This gives you access to all the core event methods and to the game loop.

You can already override the drawWorld() method and use any raylib functions to draw on the screen.

Note that both drawWorld() and drawGame() are relative to the camera, but not drawUI().

Notes: magique uses a fixes timestep update thread. It runs at a stable 60 (configurable) ticks per second. This makes
many things easier and removes the timestep variable from all functions.

## Creating the first entity

`magique` automatically creates a camera in the beginning.
To control the position of the camera assign it to any entity, and it will follow the entities position.

**Note:** You have to create and add the `EntityType` enum yourself. It should contain the different types of entities
in
the game e.g. _PLAYER, ENEMY_.

To create a new entity we first need to define how to create it.
Call `magique::RegisterEntity()` and pass the type of the entity and its create function. This should be a lambda:

```cpp
    // Register the player entity
    magique::RegisterEntity(EntityID::PLAYER,
                            [](entt::registry& registry, entt::entity entity)
                            {
                                magique::GiveActor(entity);                           
                                magique::GiveCamera(entity);                               
                            });
```

Use the provided `magique::Give...` to assign components to the newly created entity.
You should probably assign it the actor and the camera components.

Now that we defined the blueprint for this entity we can simply create it by calling `ecs/ECS::CreateEntity()` and
passing in the type, a position and a map. This adds a new instance of this entity to the registry, built according to
the blueprint.

**Note:** You have to create the MapID enum and yourself. It should contain the different level identifiers e.g.
_LEVEL_1, TUTORIAL, MAGMA_CAVE_.

## Drawing the first entity

After creating your entity and overriding the drawGame() method of core magique::Game class you can start drawing the entities. 

