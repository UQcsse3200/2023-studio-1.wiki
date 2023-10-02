##  Terrain Movement Modifiers Overview
The `TerrainTile` class contains a private float _speedModifier_ variable which is used to represent a speed modifier to be applied to entities traversing on top of the tile. It is to act as a simple multiplier which should be used to scale the velocity vector of entities. The _speedModifier_ attribute is accessed through the `GameMap` class using the **getTile** method to return a TerrainTile and the **getSpeedModifier** method to get the speed modifier.

The `TerrainTile` class also contains a private boolean _isTraversable_ value which is used to determine if a tile is traversable or not. Non-traversable tiles are enforced via the spawning of 'invisible' entities which have collision boxes to prevent players from moving onto the tiles. The spawning of these entities is handled in the `SpaceGameArea` class, using the **getNonTraversableTileCoordinates()** from the `GameMap` class to get a list of non-traversable tiles and spawning an invisible entity using the **createInvisibleObstacle()** method from the `ObstacleFactory` for each non-traversable coordinate.

## Movement Modifiers for PlayerClass
Movement modifiers are applied to the player entity through the `PlayerActions` class using the **updateSpeed()** method. Firstly, the `Vector2` representing the player entity's position on the map is retrieved and transformed so that it is pointing to the bottom of the player entity's sprite feet. Then, the speed modifier for the tile at the transformed `Vector2` coordinate (retrieved using **getTile()** and then **getSpeedModifier()** methods) is used to scale the existing _velocityScale_. This _velocityScale_ is used scale the speed of the player entity, resulting in the terrain speed modifier being applied to the movement speed of the player entity.

## Movement Modifiers for non-Player entities
Movement modifiers are applied to non-player entities through the `PhysicsMovementComponent` class. However, it was **not implemented during Sprint2**. This is because the `PhysicsMovementComponent` and none of it's variables stored a pointer to the `GameMap` class, preventing the use of the **getTile** methods to get the _speedModifier_ value. **This will be fixed next sprint after the `GameMap` class has been slightly overhauled to allow for easier access of variables**.

## Traversable and Non-Traversable Terrain

The following tiles are traversable.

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
### Lava Ground
![image](https://github.com/UQcsse3200/2023-studio-1/blob/main/assets/wiki/Map_System/TerrrainTileSprites/lavaGround_1.png)
![image](https://github.com/UQcsse3200/2023-studio-1/blob/main/assets/wiki/Map_System/TerrrainTileSprites/lavaGround_2.png)
![image](https://github.com/UQcsse3200/2023-studio-1/blob/main/assets/wiki/Map_System/TerrrainTileSprites/lavaGround_3.png)
### Gravel
![image](https://github.com/UQcsse3200/2023-studio-1/blob/main/assets/wiki/Map_System/TerrrainTileSprites/gravel_1.png)
### Flowing Water
![image](https://github.com/UQcsse3200/2023-studio-1/blob/main/assets/wiki/Map_System/TerrrainTileSprites/flowingWater_1.png)

The following tiles are not traversable and hence have no movement modifier.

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

## Movement Modifiers
### Path Movement Speed: 1.2
![image](https://github.com/UQcsse3200/2023-studio-1/blob/main/assets/wiki/Map_System/TerrrainTileSprites/dirtPathBottom.png)
![image](https://github.com/UQcsse3200/2023-studio-1/blob/main/assets/wiki/Map_System/TerrrainTileSprites/dirtPathLeft.png)
![image](https://github.com/UQcsse3200/2023-studio-1/blob/main/assets/wiki/Map_System/TerrrainTileSprites/dirtPathRight.png)
![image](https://github.com/UQcsse3200/2023-studio-1/blob/main/assets/wiki/Map_System/TerrrainTileSprites/dirtPathTop.png)
### Beach Movement Speed: 0.9
![image](https://github.com/UQcsse3200/2023-studio-1/blob/main/assets/wiki/Map_System/TerrrainTileSprites/beach_1.png)
![image](https://github.com/UQcsse3200/2023-studio-1/blob/main/assets/wiki/Map_System/TerrrainTileSprites/beach_2.png)
![image](https://github.com/UQcsse3200/2023-studio-1/blob/main/assets/wiki/Map_System/TerrrainTileSprites/beach_3.png)
### Grass Movement Speed: 1.0
![image](https://github.com/UQcsse3200/2023-studio-1/blob/main/assets/wiki/Map_System/TerrrainTileSprites/grass_1.png)
![image](https://github.com/UQcsse3200/2023-studio-1/blob/main/assets/wiki/Map_System/TerrrainTileSprites/grass_2.png)
![image](https://github.com/UQcsse3200/2023-studio-1/blob/main/assets/wiki/Map_System/TerrrainTileSprites/grass_3.png)
### Dirt Movement Speed: 1.0
![image](https://github.com/UQcsse3200/2023-studio-1/blob/main/assets/wiki/Map_System/TerrrainTileSprites/dirt_1.png)
![image](https://github.com/UQcsse3200/2023-studio-1/blob/main/assets/wiki/Map_System/TerrrainTileSprites/dirt_2.png)
![image](https://github.com/UQcsse3200/2023-studio-1/blob/main/assets/wiki/Map_System/TerrrainTileSprites/dirt_3.png)
### Shallow Water Movement Speed: 0.4
![image](https://github.com/UQcsse3200/2023-studio-1/blob/main/assets/wiki/Map_System/TerrrainTileSprites/water_1.png)
![image](https://github.com/UQcsse3200/2023-studio-1/blob/main/assets/wiki/Map_System/TerrrainTileSprites/water_2.png)
![image](https://github.com/UQcsse3200/2023-studio-1/blob/main/assets/wiki/Map_System/TerrrainTileSprites/water_3.png)
### Desert Movement Speed: 0.8
![image](https://github.com/UQcsse3200/2023-studio-1/blob/main/assets/wiki/Map_System/TerrrainTileSprites/desert_1.png)
![image](https://github.com/UQcsse3200/2023-studio-1/blob/main/assets/wiki/Map_System/TerrrainTileSprites/desert_2.png)
![image](https://github.com/UQcsse3200/2023-studio-1/blob/main/assets/wiki/Map_System/TerrrainTileSprites/desert_3.png)
### Snow Movement Speed: 0.8
![image](https://github.com/UQcsse3200/2023-studio-1/blob/main/assets/wiki/Map_System/TerrrainTileSprites/snow_1.png)
![image](https://github.com/UQcsse3200/2023-studio-1/blob/main/assets/wiki/Map_System/TerrrainTileSprites/snow_2.png)
![image](https://github.com/UQcsse3200/2023-studio-1/blob/main/assets/wiki/Map_System/TerrrainTileSprites/snow_3.png)
### Ice Movement Speed: 1.5
![image](https://github.com/UQcsse3200/2023-studio-1/blob/main/assets/wiki/Map_System/TerrrainTileSprites/ice_1.png)
![image](https://github.com/UQcsse3200/2023-studio-1/blob/main/assets/wiki/Map_System/TerrrainTileSprites/ice_2.png)
### Lava Ground Movement Speed: 0.7
![image](https://github.com/UQcsse3200/2023-studio-1/blob/main/assets/wiki/Map_System/TerrrainTileSprites/lavaGround_1.png)
![image](https://github.com/UQcsse3200/2023-studio-1/blob/main/assets/wiki/Map_System/TerrrainTileSprites/lavaGround_2.png)
![image](https://github.com/UQcsse3200/2023-studio-1/blob/main/assets/wiki/Map_System/TerrrainTileSprites/lavaGround_3.png)
### Gravel Movement Speed: 1
![image](https://github.com/UQcsse3200/2023-studio-1/blob/main/assets/wiki/Map_System/TerrrainTileSprites/gravel_1.png)
### Flowing Water Movement Speed: 0.4
![image](https://github.com/UQcsse3200/2023-studio-1/blob/main/assets/wiki/Map_System/TerrrainTileSprites/flowingWater_1.png)

## Sequence Diagram for Movement Modifiers
![Screenshot 2023-09-12 at 1 01 58 pm](https://github.com/UQcsse3200/2023-studio-1/assets/140377333/eaf1bca0-4b26-4968-bd81-dacb0993066b)

