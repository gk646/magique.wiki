# Creating a game class

To get started with magique after you setup everything you need to create a game.

To do that include: `#include <magique/core/Game.h>`
In a new header file create your own game class and subclass the magique::Game.
This gives you access to all the core event methods and to the game loop. 

You can already override the drawWorld() method and use any raylib functions to draw on the screen.

Note that both drawWorld() and drawGame() are relative to the camera, but not drawUI(). 

Notes: magique uses a fixes timestep update thread. It runs at a stable 60 (configurable) ticks per second. This makes many things easier and removes the timestep variable from all functions.

# Creating the first entity

magique automatically creates a camera in the beginning.
To control the position of the camera assign it to any entity and it will follow the entities position.

To create a new entity we first need to define how to create it. 
Call `magique::RegisterEntity()` and pass the type of the entity and its create function. This should be a lambda:

```cpp
 // Register the player entity
    magique::RegisterEntity(EntityID::PLAYER,
                            [](entt::registry& registry, entt::entity entity)
                            {
                                magique::GiveActor(entity);
                                magique::GiveScript(entity);
                                magique::GiveComponent<PlayerStatsC>(entity);
                                // Texture dimensions scaled with 3 - and rotate around the middle
                                magique::GiveCollision(entity, magique::RECT, 36, 36, 18, 18);
                            });
```

Note: You have to create and add the `EntityType` enum yourself. It should contain all the distinct types of entities in the game (PLAYER, ENEMY...)

