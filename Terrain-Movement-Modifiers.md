##  Terrain Movement Modifiers

Firstly, the `TerrainTile` class is an object representing a tile on the map. It gives access to each given tile using a world coordinate position and stores the information associated with that tile. This includes tile characteristics such as its traversability given by `isTraversable` and a speed modifier given by `speed` for its tile type. For all traversable tiles, the speed variable modifies the entities movement speed while they are situated over that tile. The modifiers are as follows and are subject to change.

### Path Movement Speed: 1.2
![image](https://github.com/UQcsse3200/2023-studio-1/blob/main/assets/wiki/Map_System/TerrrainTileSprites/dirtPathBottom.png)
![image](https://github.com/UQcsse3200/2023-studio-1/blob/main/assets/wiki/Map_System/TerrrainTileSprites/dirtPathLeft.png)
![image](https://github.com/UQcsse3200/2023-studio-1/blob/main/assets/wiki/Map_System/TerrrainTileSprites/dirtPathRight.png)
![image](https://github.com/UQcsse3200/2023-studio-1/blob/main/assets/wiki/Map_System/TerrrainTileSprites/dirtPathTop.png)
### Beach Movement Speed: 0.9
![image](https://github.com/UQcsse3200/2023-studio-1/blob/main/assets/wiki/Map_System/TerrrainTileSprites/beach_1.png)
![image](https://github.com/UQcsse3200/2023-studio-1/blob/main/assets/wiki/Map_System/TerrrainTileSprites/beach_2.png)
![image](https://github.com/UQcsse3200/2023-studio-1/blob/main/assets/wiki/Map_System/TerrrainTileSprites/beach_3.png)
### Grass Movement Speed: 1.1
![image](https://github.com/UQcsse3200/2023-studio-1/blob/main/assets/wiki/Map_System/TerrrainTileSprites/grass_1.png)
![image](https://github.com/UQcsse3200/2023-studio-1/blob/main/assets/wiki/Map_System/TerrrainTileSprites/grass_2.png)
![image](https://github.com/UQcsse3200/2023-studio-1/blob/main/assets/wiki/Map_System/TerrrainTileSprites/grass_3.png)
### Dirt Movement Speed: 0.7
![image](https://github.com/UQcsse3200/2023-studio-1/blob/main/assets/wiki/Map_System/TerrrainTileSprites/dirt_1.png)
![image](https://github.com/UQcsse3200/2023-studio-1/blob/main/assets/wiki/Map_System/TerrrainTileSprites/dirt_2.png)
![image](https://github.com/UQcsse3200/2023-studio-1/blob/main/assets/wiki/Map_System/TerrrainTileSprites/dirt_3.png)
### Shallow Water Movement Speed: 0.9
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
### Flowing Water Movement Speed: 1.3
![image](https://github.com/UQcsse3200/2023-studio-1/blob/main/assets/wiki/Map_System/TerrrainTileSprites/flowingWater_1.png)