The sample game provided with the game engine is physics-based, which means that all movement and collisions is handled by a physics simulation. You are not required to use this in your game, so feel free to modify or remove the provided physics code. The popular Box2D library is used to simulate physics. [Box2D documentation](https://box2d.org/documentation/index.html) is highly recommended reading before writing any physics-related code.

# Key Components
* `PhysicsComponent`: This registers an entity as part of the physics engine and allows it to be moved around by physics.
* `ColliderComponent`: Adds a collider to the entity, which lets it collide with other colliders (e.g. obstacles, enemies).
* `HitboxComponent`: A simple subclass of `ColliderComponent` that creates a sensor-only collider. Useful for detecting collisions without actually colliding.
* `PhysicsMovementComponent`: Provides movement for a physics-enabled entity by applying forces in the desired direction. This can steer an entity in a specific direction, and is used in the base game for the player and ghost enemies.
* `PhysicsEngine`: Performs the actual physics simulation. You don't have to interact with this directly.

# Key Features
* **Collision Events**: All collisions trigger start/end events on the colliding entities. This can be used for combat hitboxes, triggering events when players enter areas, etc. See `PhysicsContactListener` [(code)](../blob/main/source/core/src/main/com/deco2800/game/physics/PhysicsContactListener.java).
* **Raycasting**: Raycasting means firing a line in a certain direction and detecting any collisions. This is used in the sample game to calculate line of sight for enemies. See `PhysicsEngine.raycast()` [(code)](../blob/main/source/core/src/main/com/deco2800/game/physics/PhysicsEngine.java).

# Further Reading
* [Box2D documentation](https://box2d.org/documentation/index.html)
* [Physics Timestep](https://gafferongames.com/post/fix_your_timestep/)