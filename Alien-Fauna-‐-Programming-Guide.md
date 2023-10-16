# Introduction 

This wiki page outlines implementation and example usage of alien fauna in the game.

## Adding Animals
New animals can be added in the NPCFactory. See [Adding Animals](https://github.com/UQcsse3200/2023-studio-1/wiki/Alien-Fauna-Implementation-%E2%80%90-Adding-Animals).

## Animal Movement Behaviour
An animal's movement behaviour is dictated by adding tasks to the [AITaskComponent](https://github.com/UQcsse3200/2023-studio-1/wiki/AI).
### Running Away Task
<img width="650" src="https://github.com/UQcsse3200/2023-studio-1/assets/98884418/7bb3622f-5050-426b-ace9-b4c16f9a43cf" >

## Taming
Taming passive animals are implemented in `TamableComponent`. See [Taming Animals](https://github.com/UQcsse3200/2023-studio-1/wiki/Taming-Animals).

## Animations
Animal animations are implemented using the [AnimationRenderComponent](https://github.com/UQcsse3200/2023-studio-1/wiki/Animations) and are handled using the [AnimalAnimationController](https://github.com/UQcsse3200/2023-studio-1/wiki/Alien-Fauna-%E2%80%90-Animations).

## Attack Patterns
Hostile combat (including melee attacks and projectiles) are implemented using AttackPatternComponent. [Attack Patterns](https://github.com/UQcsse3200/2023-studio-1/wiki/Attack-Patterns)

## Player Combat
Player combat is implemented using [Player Combat](https://github.com/UQcsse3200/2023-studio-1/wiki/Player-Combat).

## Projectiles
Hostile animal projectiles are implemented using [Projectiles](https://github.com/UQcsse3200/2023-studio-1/wiki/Projectiles).

## Indicator
Indicators appear on the screen to notify the player that there are hostiles in the area that they must defeat. [Entity Indicator](https://github.com/UQcsse3200/2023-studio-1/wiki/Entity-Indicator)


## Adding interactions with animals and other non-tile entities
Detecting animals in range of player, as well as the animals detecting player / plants to attack is implemented using InteractionDetector. Please read https://github.com/UQcsse3200/2023-studio-1/wiki/Interaction-with-non%E2%80%90tile-entities

## Animal Drops
Animal drops occur either periodically or due to events (such as feeding or killing an animal). This is handled by the [MultiDropComponent](https://github.com/UQcsse3200/2023-studio-1/wiki/Entity-Drops)

## Animal Spawning
Animals can be spawned by spawning entities in `SpaceGameArea`. Animals also spawn periodically. This is handled by the [EntitySpawner](https://github.com/UQcsse3200/2023-studio-1/wiki/EntitiesSpawner)
 