# Introduction 

This wiki page outlines implementation and usage of alien fauna in the game.

## Adding Animals
New animals can be added in the NPCFactory. See [Adding Animals](https://github.com/UQcsse3200/2023-studio-1/wiki/Alien-Fauna-Implementation-%E2%80%90-Adding-Animals).

## AI Behaviour (Movement stuff)
An animal's movement behaviour is dictated by adding tasks to the [AITaskComponent](https://github.com/UQcsse3200/2023-studio-1/wiki/AI). 

## Taming
Taming passive animals are implemented in `TamableComponent`. See [Taming Animals](https://github.com/UQcsse3200/2023-studio-1/wiki/Taming-Animals).

## Animations
Animal animations are implemented using the [AnimationRenderComponent](https://github.com/UQcsse3200/2023-studio-1/wiki/Animations) and are handled using the [AnimalAnimationController](https://github.com/UQcsse3200/2023-studio-1/wiki/Alien-Fauna-%E2%80%90-Animations)

## Attack Patterns
Hostile combat (including melee attacks and projectiles) are implemented using AttackPatternComponent. [Attack Patterns](https://github.com/UQcsse3200/2023-studio-1/wiki/Attack-Patterns)

## Projectiles
Hostile animal projectiles are implemented using [Projectiles](https://github.com/UQcsse3200/2023-studio-1/wiki/Attack-Patterns).

## Indicator
Indicators appear on the screen to notify the player that there are hostiles in the area that they must defeat. [Entity Indicator](https://github.com/UQcsse3200/2023-studio-1/wiki/Entity-Indicator)



## UML Diagrams
### Running Away Task
<img width="650" src="https://github.com/UQcsse3200/2023-studio-1/assets/98884418/7bb3622f-5050-426b-ace9-b4c16f9a43cf" >



## Adding interactions with animals and other non-tile entities
Detecting animals in range of player, as well as the animals detecting player / plants to attack is implemented using InteractionDetector. Please read https://github.com/UQcsse3200/2023-studio-1/wiki/Interaction-with-non%E2%80%90tile-entities

![OxygenEaterAttackPattern](https://github.com/UQcsse3200/2023-studio-1/assets/140485817/5f983520-116e-433c-a0ea-75de13ea6e4d)

![ProjectileComponent](https://github.com/UQcsse3200/2023-studio-1/assets/140485817/dc6e3e6f-256c-4b78-90b7-a52349062d2e)

 