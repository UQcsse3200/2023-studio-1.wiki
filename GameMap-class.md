## `GameMap` Class

The `GameMap` class is used to store and easily access and manage the components related to the game map. The 3 variables the class stores are `TerrainFactory`, `TiledMap`, and `EventHandler` instances. 

The `TerrainFactory` class is used to create the game map and is responsible for instantiating both the `TiledMap` stored in the `GameMap` class and the `TerrainComponent` used to render the map in the `SpaceGameArea` class. The class contains a function to read pre-defined maps saved in the assets folder and load them into the game.

The `TiledMap` class is used in creating the `TerrainComponent` instance. It is also important for storing a `TiledMapTileLayer` instance which holds a 2D array of `Cell` objects used to store the `TerrainTile` objects. The `GameMap` class provides some functions to directly access the properties of these `TerrainTile` objects.

The `EventHandler` variable was included just in case the Map needs to handle events in the future. It currently does not serve any purpose.

The `GameMap` class has the following public functions:
* getTerrainFactory(): _returns the `TerrainFactory` instance stored in the `GameMap` class._
* getTiledMap(): _returns the `TiledMap` instance stored in the `GameMap` class._
* getEventHandler(): _returns the `EventHandler` instance stored in the `GameMap` class. _
* getMapSize(): _Returns the `GridPoint2` instance which stores the size of the map._
* getTilegetTile(GridPoint2 gridPoint): _Returns the 'TerrainTile' instance at a certain position on the map. The values in the GridPoint2 class directly correlate to the coordinates of the TerrainTiles on the map layer._
* getTilegetTile(Vector2 vector): _Returns the 'TerrainTile' instance at a certain position on the map. The values in the Vector2 class are transformed to get the corresponding TerrainTile on the map layer._
* vectorToTileCoordinates(Vector2 vector): _Converts a Vector2 instance into a GridPoint2 instance representing the same TerrainTile position on the map layer._
* tileCoordinatesToVector(GridPoint2 gridPoint2): _Converts a GridPoint2 instance into a Vector2 instance representing the same TerrainTile position on the map layer._


## UML Diagram of Map System
![image](https://github.com/UQcsse3200/2023-studio-1/blob/main/assets/wiki/Map_System/MapSystemUML.png)