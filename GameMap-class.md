## `GameMap` Class

The `GameMap` class is used to store and easily access and manage the components related to the game map. The 4 variables the class stores are `TerrainFactory`, `TiledMap`, `TerrainComponent`, and `Logger` instances. 

The `TerrainFactory` class is used to create the game map and is responsible for instantiating both the `TiledMap` stored in the `GameMap` class and the `TerrainComponent` used to render the map in the `SpaceGameArea` class. The class contains a function to read pre-defined maps saved in the assets folder and load them into the game.

The `TiledMap` class is used in creating the `TerrainComponent` instance. It is also important for storing a `TiledMapTileLayer` instance which holds a 2D array of `Cell` objects used to store the `TerrainTile` objects. The `GameMap` class provides some functions to access these `TerrainTile` objects.

The `Logger` instance was included to allow for the logging of info and debugging statements.

The `GameMap` class has the following public functions:
* **GameMap(TerrainFactory terrainFactory)**: Instantiates a `GameMap` class instance.
* **TerrainFactory getTerrainFactory()**: Returns the `TerrainFactory` instance.
* **TiledMap getTiledMap()**: Returns the `TiledMap` instance.
* **TerrainComponent getTerrainComponent()**: Returns the `TerrainComponent` instance.
* **void setTerrainComponent(TerrainComponent terrainComponent)**: Sets the `TerrainComponent` instance.
* **public GridPoint2 getMapSize()**: Returns a copy of the `GridPoint2` instance containing the map size.
* **TerrainTile getTile(GridPoint2 gridPoint)**: Gets the `TerrainTile` at the specified `GridPoint2` instance.
* **TerrainTile getTile(Vector2 vector)**: Gets the `TerrainTile` at the specified `Vector2` instance.
* **Vector2 tileCoordinatesToVector(GridPoint2 gridPoint2)**: Converts a `GridPoint2` instance into its corresponding `Vector2` instance.
* **GridPoint2 vectorToTileCoordinates(Vector2 vector)**: Converts a `Vector2` instance into its corresponding `GridPoint2` instance.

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