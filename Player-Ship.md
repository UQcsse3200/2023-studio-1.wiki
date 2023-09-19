The Player Ship aims to bring together most of the systems implemented in our game in a way that gives the player purpose. It will extend on already implemented tiles, items, rewards & entitites, and will work closely with the quest framework in hopes of creating a meaningful player experience. 

This page details the higher level design of how components will extend on existing functionality, how they will interact with each other, and how they will interact with the quest framework & storyline.

# `Ship` Entity
The `Ship` Entity will be a physical structure placed on the map. It will be able to be interacted with by the player, and will visually update to match its current 'repair' state. Along with the already implemented `PhysicsComponent` and `ColliderComponent`, the `Ship` Entity will contain the following new components:

### `ShipProgressComponent`
This component will handle the `Ship`'s internal state of repair. It will listen for `addArtefact` events on the [`Ship` Entity](./Player-Ship#ship-entity), which will pass the number of [Ship Artefact Items](./Player-Ship#ship-artefact-item) the player is using on the ship, and increment its internal state of repair by that amount. It will also trigger a `progressUpdated` event on the [`Ship` Entity](./Player-Ship#ship-entity) along with the current state of repar for other components to use.

### `ShipTimeSkipComponent`
After a certain number of repairs is reached, the player will be able to 'sleep' through the night by interacting with the ship. This component will handle listening for the `progressUpdated` events triggered by the [`ShipProgressComponent`](./Player-Ship#shipprogresscomponent), and will 'unlock' the sleeping functionality after the threshold has been reached. It will also listen for `timeSkip` events which will be triggered by the player interacting with the ship. Once the sleeping functionality is unlocked and a `timeSkip` event is triggered, this component will handle calling the time service to skip to the next morning. 

### `ShipAnimationController`
This component will function as a way of visually showing the [`Ship` Entity's](./Player-Ship#ship-entity) repair state. It will listen for `progressUpdated` events, and change the current animation depending on thresholds that are reached. For sprint 3, these will be simply showing more parts of a single sprite, but in the future this would control actual animations. 

### `ShipLightComponent` [sprint 3 bonus]
Similar to the sleeping functionality, once a certain number of repairs is reached the ship will be able to emit a light. This will extend on the `AuraLightComponent` with the additional functionality of handling when the light is unlocked.

### `ShipUIComponent` [sprint 3 bonus]
This component will help the player understand the ship functionality and minimise the need for multiple hotkeys for sleep, light & repair functionality.

# Ship Artefact Item
This will be an item added to the `ItemFactory`, and can be obtained either as a quest reward, or by digging up a tile with a [`ShipArtefactTileComponent`](./Player-Ship#shipartefacttilecomponent). If the player is carrying one or more of these, they can interact with the ship to increase its repair state.

# `ShipDebris` Entity
Upon starting the game, a fixed amount of `ShipDebris` will be spawned around the `Ship`. It will take up the size of a block similar to a plant. `ShipDebris` can be removed ('cleared') from the map by the player using a shovel, but it does _not_ drop any items and therefore cannot be placed by the player. It will trigger a `debrisCleared` event on the `MissionManager` as clearing it will be a requirement for certain quests. 

When a quest reward is a [Ship Artefact Clue Item](./Player-Ship#ship-artefact-clue-item) that generates a tile with a [`ShipArtefactTileComponent`](./Player-Ship#shipartefacttilecomponent) on the map, a `ShipDebris` Entity will also spawn on top of the tile containing a [`ShipArtefactTileComponent`](./Player-Ship#shipartefacttilecomponent) to make its position obvious to the player.

# `ShipArtefactTileComponent`
These tiles will generate once a player receives a [Ship Artefact Clue Item](./Player-Ship#ship-artefact-clue-item) as a quest reward. Similar to the Crop Tiles, these will take up the space of one Terrain Tile, and are able to be interacted with through a `shovel` event. Upon a player successfully using a shovel on the tile, a [Ship Artefact Item](./Player-Ship#ship-artefact-item) will be dropped, and the tile destroyed. The corresponding [Ship Artefact Clue Item](./Player-Ship#ship-artefact-clue-item) in the player's inventory will also be destroyed.

# Ship Artefact Clue Item
This will be an item added to the `ItemFactory`, and can be obtained either as a quest reward. It will have an internal state that contains a random, valid tile location for spawning an artefact. Upon collection by the player, the item will trigger a tile to spawn with a [`ShipArtefactTileComponent`](./Player-Ship#shipartefacttilecomponent) at its stored location. A [`ShipDebris` Entity](./Player-Ship#shipdebris-entity) will also spawn in this same location. 

Currently the player will be able to find this location by seeing the [`ShipDebris` Entity](./Player-Ship#shipdebris-entity), however ideally there would be some sort of HUD that shows a user friendly location (e.g. north-west) while the player has a Ship Artefact Clue Item in their inventory.

# `ShipEater` Entity [sprint 3 bonus]
The `ShipEater` is an entity that has a chance of spawning when a player destroys a [`ShipDebris` Entity](./Player-Ship#shipdebris-entity). Upon spawning, they move towards the  [`Ship` Entity](./Player-Ship#ship-entity). Once close enough, they will periodically _decrease_ the repair state of the ship. `ShipEater` Entities will only have a chance to spawn once the player unlocks weapons (part of the [Home Sick Quest](../Storyline#quest-home-sick)) so that they can have a chance to defeat them.

Note: any existing unlocks on the ship (e.g. time skip or light) will _not_ be removed as the repair state decreases, but further progress will be hindered. 
