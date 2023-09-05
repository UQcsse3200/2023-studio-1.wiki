##  `GameMap`

The `GameMap` class is used to store and easily access and manage the components related to the game map. The 3 variables the class stores are `TerrainFactory`, `TiledMap`, and `EventHandler` instances. 

The `TerrainFactory` class is used to create the game map and is responsible for instantiating both the `TiledMap` stored in the `GameMap` class and the `TerrainComponent` used to render the map in the `SpaceGameArea` class. The class contains a function to read pre-defined maps saved in the assets folder and load them into the game.

The `TiledMap` class is used in creating the `TerrainComponent` instance. It is also important for storing a `TiledMapTileLayer` instance which holds a 2D array of `Cell` objects used to store the `TerrainTile` objects. The `GameMap` class provides some functions to directly access the properties of these `TerrainTile` objects.

The `EventHandler` variable was included just in case the Map needs to handle events in the future. It currently does not serve any purpose.

The `GameMap` class has the following public functions:
* getTerrainFactory(): _returns the `TerrainFactory` instance stored in the `GameMap` class._
* getTiledMap(): _returns the `TiledMap` instance stored in the `GameMap` class._
* getEventHandler(): _returns the `EventHandler` instance stored in the `GameMap` class. _
* getMapSize(): _Returns the `GridPoint2` instance which stores the size of the map._
* getTile(int x, int y): _Returns the 'TerrainTile' instance at a certain position on the map._ **This is still under development as we further explore and test how coordinates work within the game system, resulting in this function and the following functions to not work as intended.**
* worldCoordinatesToScreenPosition(int x, int y): _Conversion function that gets the centre of a tile from a coordinate position._
* getTileTerrainCategory(int x, int y): _Returns the terrain category at a specified tile._
* setTileTerrainCategory(TerrainTile.TerrainCategory terrainCategory, int x, int y): _Sets the terrainCategory at the specified tile to the provided terrainCategory._
* isTileTraversable(int x, int y): _Returns whether the specified terrain is traversable._
* isTileOccupied(int x, int y): _Returns whether the specified terrain is occupied._
* setTileOccupied(int x, int y): _Sets the specified tile as being occupied._
* setTileUnoccupied(int x, int y): _Sets the specified tile as being unoccupied._
* isTileTillable(int x, int y): _Returns whether the specified terrain is tillable._

## UML Diagram of Map System
![image](https://github.com/UQcsse3200/2023-studio-1/blob/main/assets/wiki/Map_System/MapSystemUML.png)

##  `TerrainTile`

The map is made up of TerrainTiles. Each `TerrainTile` represents a single tile on the map. The `TerrainTile` class was a pre-existing class which was included in the base game engine. It has been modified to include several new properties/class variables that represent the `TerrainTile`'s state as well as new methods which can be used by the map entity to retrieve/modify its state.

The `TerrainTile` clas## s has the following class variables along with their associated class methods for modifying/retrieving these values. All of the methods and class variables are defined in the javadocs which can be found here. NEED LINK
####  `terrainCategory`
This variable is used to store the terrain type of the tile as defined by the `public enum TerrainCategory` included in the `TerrainTile` class. The `terrainCategory` value that a `TerrainTile` has is used to determine the values of some of the other class variables upon instantiation. It also determines the sprite used to represent the TerrainTile in the the game area. There are two methods associated with the `terrainCategory` class variable, `getTerrainCategory` and `setTerrainCategory` which both retrieve and set the variable value respectively.
####  `isTraversable`
This class variable is used to store whether a `TerrainTile` is traversable by any player/NPC entity. It is defined during the `TerrainTile` initialisation based on the `terrainCategory` value. There is only one method associated with the `isTraversable` class variable and it is the `isTraversable` which returns the variable value.
####  `isOccupied`
This class variable is used to store whether there is a stationary entity (such as a crop tile) that is located in the same grid position as the `TerrainTile`. Note that this variable is only a `boolean` and does not store or reference the entity which is located at the same position if the tile is occupied. There are three methods associated with this class variable, `isOccupied`, `setOccupied`, and `setUnOccupied` which return the value of the variable, set it to true and set it to false respectively.
####  `isTillable`
This class variable is used to store whether a tile is tillable or not (can be used to plant crops). This is also defined during the `TerrainTile` initialisation based on the `terrainCategory` value. It has one associated method, `isTillable`, which returns the variable value.
####  `cropTile`
This class variable is used to store a `cropTile` entity which occupies the `terrainTile`. Is set to `null` when the class is initialised. There are three methods associated with this class variable, `getCropTile`, `setCropTile` and `removeCropTile` which returns the `cropTile` that occupies the `terrainTile`, sets the `cropTile` which occupies the `terrainTile` and removes the `cropTile` which occupies the `terrainTile` respectively.

## `TerrainTile` Sprites
These sprites are supposed to display an 'Alien' planet's terrain so not all sprites will look exactly like earth terrain with different colours such as purple being used extensively.
### Path
![image](https://github.com/UQcsse3200/2023-studio-1/blob/main/assets/wiki/Map_System/TerrrainTileSprites/dirtPathBottom.png)
![image](https://github.com/UQcsse3200/2023-studio-1/blob/main/assets/wiki/Map_System/TerrrainTileSprites/dirtPathLeft.png)
![image](https://github.com/UQcsse3200/2023-studio-1/blob/main/assets/wiki/Map_System/TerrrainTileSprites/dirtPathRight.png)
![image](https://github.com/UQcsse3200/2023-studio-1/blob/main/assets/wiki/Map_System/TerrrainTileSprites/dirtPathTop.png)
### Beach
![image](https://github.com/UQcsse3200/2023-studio-1/blob/main/assets/wiki/Map_System/TerrrainTileSprites/beach_1.png)
![image](https://github.com/UQcsse3200/2023-studio-1/blob/main/assets/wiki/Map_System/TerrrainTileSprites/beach_2.png)
![image](https://github.com/UQcsse3200/2023-studio-1/blob/main/assets/wiki/Map_System/TerrrainTileSprites/beach_3.png)
### Grass
![image](https://github.com/UQcsse3200/2023-studio-1/blob/main/assets/wiki/Map_System/TerrrainTileSprites/grass_1.png)
![image](https://github.com/UQcsse3200/2023-studio-1/blob/main/assets/wiki/Map_System/TerrrainTileSprites/grass_2.png)
![image](https://github.com/UQcsse3200/2023-studio-1/blob/main/assets/wiki/Map_System/TerrrainTileSprites/grass_3.png)
### Dirt
![image](https://github.com/UQcsse3200/2023-studio-1/blob/main/assets/wiki/Map_System/TerrrainTileSprites/dirt_1.png)
![image](https://github.com/UQcsse3200/2023-studio-1/blob/main/assets/wiki/Map_System/TerrrainTileSprites/dirt_2.png)
![image](https://github.com/UQcsse3200/2023-studio-1/blob/main/assets/wiki/Map_System/TerrrainTileSprites/dirt_3.png)
### Shallow Water
![image](https://github.com/UQcsse3200/2023-studio-1/blob/main/assets/wiki/Map_System/TerrrainTileSprites/water_1.png)
![image](https://github.com/UQcsse3200/2023-studio-1/blob/main/assets/wiki/Map_System/TerrrainTileSprites/water_2.png)
![image](https://github.com/UQcsse3200/2023-studio-1/blob/main/assets/wiki/Map_System/TerrrainTileSprites/water_3.png)
### Desert
![image](https://github.com/UQcsse3200/2023-studio-1/blob/main/assets/wiki/Map_System/TerrrainTileSprites/desert_1.png)
![image](https://github.com/UQcsse3200/2023-studio-1/blob/main/assets/wiki/Map_System/TerrrainTileSprites/desert_2.png)
![image](https://github.com/UQcsse3200/2023-studio-1/blob/main/assets/wiki/Map_System/TerrrainTileSprites/desert_3.png)
### Snow
![image](https://github.com/UQcsse3200/2023-studio-1/blob/main/assets/wiki/Map_System/TerrrainTileSprites/snow_1.png)
![image](https://github.com/UQcsse3200/2023-studio-1/blob/main/assets/wiki/Map_System/TerrrainTileSprites/snow_2.png)
![image](https://github.com/UQcsse3200/2023-studio-1/blob/main/assets/wiki/Map_System/TerrrainTileSprites/snow_3.png)
### Ice
![image](https://github.com/UQcsse3200/2023-studio-1/blob/main/assets/wiki/Map_System/TerrrainTileSprites/ice_1.png)
![image](https://github.com/UQcsse3200/2023-studio-1/blob/main/assets/wiki/Map_System/TerrrainTileSprites/ice_2.png)
### Deep Water
![image](https://github.com/UQcsse3200/2023-studio-1/blob/main/assets/wiki/Map_System/TerrrainTileSprites/deepWater_1.png)
![image](https://github.com/UQcsse3200/2023-studio-1/blob/main/assets/wiki/Map_System/TerrrainTileSprites/deepWater_2.png)
![image](https://github.com/UQcsse3200/2023-studio-1/blob/main/assets/wiki/Map_System/TerrrainTileSprites/deepWater_3.png)
### Rock
![image](https://github.com/UQcsse3200/2023-studio-1/blob/main/assets/wiki/Map_System/TerrrainTileSprites/stone_1.png)
![image](https://github.com/UQcsse3200/2023-studio-1/blob/main/assets/wiki/Map_System/TerrrainTileSprites/stone_2.png)
![image](https://github.com/UQcsse3200/2023-studio-1/blob/main/assets/wiki/Map_System/TerrrainTileSprites/stone_3.png)
### Lava
![image](https://github.com/UQcsse3200/2023-studio-1/blob/main/assets/wiki/Map_System/TerrrainTileSprites/lava_1.png)
### Lava Ground
![image](https://github.com/UQcsse3200/2023-studio-1/blob/main/assets/wiki/Map_System/TerrrainTileSprites/lavaGround_1.png)
![image](https://github.com/UQcsse3200/2023-studio-1/blob/main/assets/wiki/Map_System/TerrrainTileSprites/lavaGround_2.png)
![image](https://github.com/UQcsse3200/2023-studio-1/blob/main/assets/wiki/Map_System/TerrrainTileSprites/lavaGround_3.png)
### Gravel
![image](https://github.com/UQcsse3200/2023-studio-1/blob/main/assets/wiki/Map_System/TerrrainTileSprites/gravel_1.png)
### Flowing Water
![image](https://github.com/UQcsse3200/2023-studio-1/blob/main/assets/wiki/Map_System/TerrrainTileSprites/flowingWater_1.png)

##  Map Loading
The map is loaded in the start of the game from the following repository location: source/core/assets/configs/Map.txt.
In this text file, each character represents one of the above terrain tile sprites which are found in source/core/assets/images/.
The following characters are assigned to the following sprites.

* b:   images/beach_1.png
* B: images/beach_2.png
* c: images/beach_3.png
* d: images/deepWater_1.png
* D: images/deepWater_2.png
* s: images/desert_1.png
* C: images/desert_2.png
* S: images/desert_3.png
* /: images/dirt_1.png
* r: images/dirt_2.png
* R: images/dirt_3.png
* v: images/dirtPathBottom.png
* <: images/dirtPathLeft.png
* '>': images/dirtPathRight.png
* ^: images/dirtPathTop.png
* #: images/flowingWater_1.png
* %: images/gravel_1.png
* g: images/grass_1.png
* G: images/grass_2.png
* f: images/grass_3.png
* i: images/ice_1.png
* I: images/ice_2.png
* l: images/lava_1.png
* L: images/lavaGround_1.png
* m: images/lavaGround_2.png
* M: images/lavaGround_3.png
* w: images/water_1.png
* W: images/water_2.png
* !: images/water_3.png
* p: images/snow_1.png
* P: images/snow_2.png
* @: images/snow_3.png
* &: images/stone_1.png
* +: images/stonePath_1.png

The map orientation of the text file is preserved when the game is started and the map is loaded. Any new map can be designed and added into the game by using the above symbols and adding the text file to the config folder. To ensure that the new map is loaded in instead of the one currently used, change the `path1` and `path2` `TerrainFactory` class variables to match to include the new map text file name that you have added to the config file.


































































