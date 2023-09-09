# Save / Load game
## Save
### Saving your progress
To save simply bring up the menu screen (press escape [Esc]) and click 'Save', the rest will take of it self!

## Load
### Loading your progress
To load the game simply click the 'continue' button on the main menu or 'load' on the pause screen, this should load you into where you left off!

## Programming choices

### Overall Design
The design of the same save/load system involves serialising all important game components and saving them to a file. To achieve this, a GameState class was defined which stores all the key game attributes. This class can be serialised and deserialised using set and get methods in the SaveGame class. In addition to this, all attributes (in the GameState) must implement a serialisable/deserialisable method in order for this system to work. The following class diagram highlights key methods and attributes.

![image](https://github.com/UQcsse3200/2023-studio-1/blob/main/assets/wiki/Save-Load.png)

### File Format
While many file formats exist and can be used for saving the game state, JSON was chosen due to its compatibility with the built-in libgdx functions and it's human readability. The save format can take the form of something like this:

```json
{
   "player":{
      "Entity":"Player",
      "x":11.179355,
      "y":21.544378,
      "components":{
         "InventoryDisplay":{

         },
         "PlayerActions":{

         },
         "PlayerAnimationController":{

         },
         "ColliderComponent":{

         },
         "InventoryComponent":{
            "inventory":{
               "item":{
                  "name":"hoe",
                  "count":1
               }
            }
         },
         "InteractionColliderComponent":{

         },
         "HitboxComponent":{

         },
         "AnimationRenderComponent":{

         },
         "PhysicsComponent":{

         }
      }
   }
}

```
### Serialisation/Deserialisation
While many objects have a default serialisation method, the save/load system uses the libgdx JSON functionality. This means that these objects must implement the "serializable" interface (write and read methods). For each game object that needed to be saved, the corresponding read/write methods were implemented accordingly.
For example, the entity class requires saving the position vector and array of all the associated components. This meant the write method was required to export this information to the JSON file.

```java
  public void write(Json json) {
    json.writeValue("Entity", getType());
    float posX = position.x;
    float posY = position.y;
    json.writeValue("x", posX);
    json.writeValue("y", posY);
    json.writeObjectStart("components");
    for (Component c : createdComponents) {
      c.write(json);
    }
    json.writeObjectEnd();
  }

```
This code creates new attributes for Entity type, x position and y position. It then iterates through the entity's components and writes them to the file (according to their implementation of the write method). 

### Making Your Own Savable Object
To make a new object savable, it must implement the "Serializable" interface which consists of a read and write method. The specifics are outlined in the libgdx documentation https://libgdx.com/wiki/utils/reading-and-writing-json.
From here, any state values (which are to be restored on load) need to specify how they are written to the JSON file in the write method. The corresponding read method restores the state of the object from the given input JSON.