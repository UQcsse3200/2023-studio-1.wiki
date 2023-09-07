# Save / Load game
## Save
### How to save your progress
To save simply bring up the menu screen (press escape [Esc]) and click 'Save', the rest will take of it self!

## Load
### How to load your progress
To load the game simply click the 'Load' button, this should load you into where you left off!

## Programming choices

### Overall Design
The design of the same save/load system involves serialising all important game components and saving them to a file. To achieve this, a GameState class was defined which stores all the key game attributes. This class can be serialised and deserialised using set and get methods in the SaveGame class. In addition to this, all attributes (in the GameState) must implement a serialisable/deserialisable method in order for this system to work. The following class diagram highlights key methods and attributes.


### File Format

### Save

### Load