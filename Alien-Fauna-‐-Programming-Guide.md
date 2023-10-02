# Introduction 

This wiki page will be a handbook on how animals/entities can be created into the game.

## Animals
## AI Behaviour (Movement stuff)
## Taming
## Animations
## Attack Patterns
Hostile combat (including melee attacks and projectiles) are implemented using attack patterns. [Attack Patterns](https://github.com/UQcsse3200/2023-studio-1/wiki/Attack-Patterns).

## Projectiles
Hostiles shoot projectiles at the player. [Projectiles](https://github.com/UQcsse3200/2023-studio-1/wiki/Attack-Patterns)

## Indicator
Indicators appear on the screen to notify the player that there are hostiles in the area that they must defeat. [Entity Indicator](https://github.com/UQcsse3200/2023-studio-1/wiki/Entity-Indicator)

## Animal Components


### Base Animal
When creating each animal, a base animal entity is used to add components that are shared across each animal.
<img width="1061" alt="image" src="https://github.com/UQcsse3200/2023-studio-1/assets/140485817/50dab88b-3df8-4021-ad1f-60d295d71560">

### Example Entity - Chicken
After creating the base animal, further components are added to each animal depending on its type. The following diagram shows what components are added to the chicken entity.
<img width="829" alt="image" src="https://github.com/UQcsse3200/2023-studio-1/assets/140485817/2d342b5a-0ab8-4906-962f-6e72092fb889">

## UML Diagrams
### Running Away Task
<img width="650" src="https://github.com/UQcsse3200/2023-studio-1/assets/98884418/7bb3622f-5050-426b-ace9-b4c16f9a43cf" >

### Tamable Component
<img width="650" src="https://github.com/UQcsse3200/2023-studio-1/assets/98884418/1085ae79-8f5b-471a-b89d-c6587169bb95">


## Animations
[Alien Fauna ‐ Animations](https://github.com/UQcsse3200/2023-studio-1/wiki/Alien-Fauna-%E2%80%90-Animations)



## Attack Patterns
To implement Hostile Attack Patterns


## Projectile


## Adding interactions with animals and other non-tile entities
Please read https://github.com/UQcsse3200/2023-studio-1/wiki/Interaction-with-non%E2%80%90tile-entities

![OxygenEaterAttackPattern](https://github.com/UQcsse3200/2023-studio-1/assets/140485817/5f983520-116e-433c-a0ea-75de13ea6e4d)

![ProjectileComponent](https://github.com/UQcsse3200/2023-studio-1/assets/140485817/dc6e3e6f-256c-4b78-90b7-a52349062d2e)

 