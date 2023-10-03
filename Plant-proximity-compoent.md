# Description
This component is used to inform the plant when the player is close enough for a plant sound to be played. This will prevent the game from being clogged
up with too many plant sound playing simultaneously.

# Variables
- `private float radius`: The radius of the hitbox area.
- `private CircleShape shape`: The shape of the hitbox area.

# Methods
- `PlantProximityComponent()`: Constructor that sets the radius float.
- `public void create()`: Set the radius for the collider and listen for relevant services.
- `private void onCollisionStart(Fixture me, Fixture other)`: Tells the plant that it is in range if the player is close by.
- `private void onCollisionEnd(Fixture me, Fixture other)`: Tells the plant it is out of range if the player is not close by.

# Usage
To incorporate the PlantProximityComponent into the plant system:

**1. Import the necessary classes**
``` Java
import com.csse3200.game.components.plants.PlantProximityComponent;
```
**2. Add the PlantProximityComponent to a plant entity **
``` Java
plant.addComponent(new PlantProximityComponent());
```