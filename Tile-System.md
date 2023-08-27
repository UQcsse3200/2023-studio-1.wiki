# Introduction

As this is a farming game, players must be able to change the game world around them, creating and modifying objects in the game as they please. For example, a player will be able to create a crop tile in the world through the use of a hoe (see [tool wiki](#TODO)), or could water a plant (see [plant wiki](#TODO)) with a bucket.

Some entities that the player creates or modifies will be arranged in a tesselating square-grid pattern. The tile system provides the factories and components of such entities, and is intended to work seamlessly with map generation, player tools, and plant behaviors.


## Process Flow

There are a number of ways in which other features can implement this tile system. The two main ways that were considered are shown in the following sequence diagrams:

<img src="https://github.com/UQcsse3200/2023-studio-1/blob/main/assets/wiki/tile-system/Tile%20System%20Sequence%20Diagram%20V2.png" width="800" />

### Terrain Entities
Certain entities, such as trees, boulders, plots of land meant for planting crops, etc, are unmoving in the scene, while other entities, such as the player or npcs, are able to move freely through the game area. To simplify the farming and building processes, the placement of unmoving entities are bound to one or more square ‘cells’ within the terrain (these entities will be referred to as ‘terrain entities’).

These terrain entities will share a common abstract base factory class, which is responsible for instantiating an entity at a given grid cell location. The behaviour of certain terrain entities can depend on the type of terrain on which the entity was spawned. For instance, the soil quality of crop tiles depend on what `TileType` the crop tile was spawned on (e.g., certain types of terrain tiles will improve the growth rate of certain plants).

Since terrain entities are bound to one or more grid cells in the game area, the `Map` (see [Map Generation](https://github.com/UQcsse3200/2023-studio-1/issues/11)) will need to know which cells of the map are occupied by terrain entities. When a terrain entity is spawned, the grid cells it occupies are marked as such. Likewise, before spawning a terrain entity, the map’s grids need to be checked to see if they are occupied.

### Usage

To create a `CropTile` at position (x,y), use the following:

```Java
TerrainCropTileFactory.createTerrainEntity(x,y);
```

This will create and register the Crop Tile entity.

### Factory Design

As this game engine uses [ECS](../wiki/Entity-Component-System-(ECS)), almost every game object is an `Entity`, which has components added to it that add functionality. As most entities have several components attached to them, [the factory design pattern](https://docs.oracle.com/javase/jndi/tutorial/objects/factory/interface.html) is used to collect all relevant information and return a single instance of a class. This significantly simplifies our methods as classes that require the creation of entities only need to provide simple arguments (eg: x and y position) without worrying about ECS related tasks (eg: registering the entity with the `EntityService`.

To simplify the implementation of factories related to terrain entities, a `TerrainEntityFactory` which is extended by concrete factories that create terrain entities (eg: crop tile entity). This design pattern also allows for the future implementation of any other factories that create entities that are placed on the terrain (eg: sprinklers, planter boxes, etc.). A concrete implementation of the `TerrainEntityFactory` is the `TerrainCropTileFactory`. This factory creates entities that have the `CropTileComponent` (see below), which are tiles that house plant entities.

### Crop Tiles

A crop tile is an entity which provides information for plots of land on which plants can be grown. When the player tills an unoccupied, tillable area on the terrain, a crop tile is instantiated through the use of a `TerrainCropTileFactory`, in the cell the player tilled.

Most of the entity’s primary functionality is provided through the usage of an attached `CropTileComponent`. This component stores numerical information such as `waterContent` and `soilQuality`, as well as boolean values `isFertilised` and `isOccupied`. The properties `waterContent`, `soilQuality` and `isFertilised` are used to calculate a growth rate, which can be accessed via a public method `getGrowthRate()`. On update, the tile’s `waterContent` decrease as a constant rate. In future sprints, the decrease rate of `waterContent` could depend on whether a plant is on the tile (or the type of plant on the tile), the quality of the soil, or the `TileType` on which the crop tile was spawned.

This entity listens to a variety of player interactions. These include:
- “water” - this event increases the `waterContent` in the tile by a constant amount
- “fertilise” - this event sets the `isFertilised` property to true
- “plant” - this event sets the `isOccupied` property to true
- “harvest” - this event, if `isOccupied` is true, sets the `isOccupied` property to false and sets the `isFertilised` property to false (in future sprints, the `soilQuality` could decrease as plants are successively harvested from a plot)

It should be noted that in order to reduce the coupling of crop tiles with plants, a `CropTileComponent` does not contain a reference to the plant that is planted on it (it only knows whether it is currently occupied or not). This way, it is the responsibility of a plant entity to query the `CropTileComponent` and update its own internal state (e.g., the amount it has grown by). This is also because a `CropTileComponent` should be able to exist in the world without a plant growing on the plot, but a plant should not be able to exist unless planted on a `CropTileComponent`.

#### Crop Tile Functions

Information will be added here regarding the growth rate functions, and the rate with which `waterContent` will decrease
