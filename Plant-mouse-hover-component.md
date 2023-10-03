# Description
This component triggers an event that indicates if the player is hovering their mouse cursor over a the plant entity that this component is attached to.

# Variables
- `private boolean showInfo`: Indicates if the cursor is over the plant.
- `private boolean plantDead`: Is true if the plant is dead and no more info should be displayed.
- `private boolean noMoreUse`: Indicates if the component is to be disposed.

# Methods
- `public void create()`: Initialise the variables for the component.
- `public void update()`: Updates the component every frame. Calls updateInfo()
- `private void updateInfo()`: Updates the information being shown on the plant info UI.
- `public void plantDied()`: Used to signal when the plant has died.

# Usage
To incorporate the PlantMouseHoverComponent into the plant system:

**1. Import the necessary classes**
``` Java
import com.csse3200.game.components.plants.PlantMouseHoverComponent;
```
**2. Add the PlantMouseHoverComponent to a plant entity **
``` Java
plant.addComponent(new PlantMouseHoverComponent());
```