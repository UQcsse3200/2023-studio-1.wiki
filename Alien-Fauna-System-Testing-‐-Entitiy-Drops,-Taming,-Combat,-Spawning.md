# Introduction
This is a guide to system testing for taming, item dropping, spawning and combat related to alien fauna. This guide proceeds with the assumption that the player already has the necessary items (e.g., food, weapons) to complete the following actions. For testing purposes the items can be directly spawned into the player's inventory in SpaceGameArea. To attain these items within the game, the player needs to complete quests and follow the wiki as required.

## How to tame an animal
**Taming and feeding integration**

1. Identify a passive, tameable animal's favourite food using the [animal wiki](https://github.com/UQcsse3200/2023-studio-1/wiki/Alien-Fauna-%E2%80%90-Passive/). This example will proceed with the Ear of Cosmic Cob item for taming a cow.

![Screenshot 2023-10-03 at 12 38 33 am](https://github.com/UQcsse3200/2023-studio-1/assets/98884418/972d7d4b-8680-4351-a4e5-8abe66b73423)

2. Locate a cow

<img width="350" alt="image" src="https://github.com/UQcsse3200/2023-studio-1/assets/98884418/19b86e84-1b95-4281-a07d-c3c7a15ad203">

3. Feed, by left clicking, as many Ear of Cosmic Cobs to the cow until a green circle appears around the cow (this process will randomised). This indicates that the cow has been tamed.

![image](https://github.com/UQcsse3200/2023-studio-1/assets/98884418/c9f5b9c8-08e8-4f66-83b8-4e7b31938907)

## How to feed an animal for item drops
**Taming and item drop integration**

1. Tame a cow
2. Feed the cow two Ear of Cosmic Cobs. This will drop space cow milk that the player can pick up

![image](https://github.com/UQcsse3200/2023-studio-1/assets/98884418/5965e26c-eecb-47d3-897f-6890575f9972)

## How to kill an animal for item drops
**Combat/Weapons and item drop integration**

1. Select the gun/sword item in the inventory and locate a cow or chicken (they drop food on death)

![image](https://github.com/UQcsse3200/2023-studio-1/assets/98884418/c75e2fe9-142a-4cd6-a154-8f8dc414b165)

2. If you're using a sword, position the player right next to the animal. If you're using a gun, aim at the animal. Left click to use the weapon.

![image](https://github.com/UQcsse3200/2023-studio-1/assets/98884418/418ae439-0bf3-4482-9b2f-c63bfb577e9a)

3. The death drop item will be dropped and the entity will be disposed of.

![image](https://github.com/UQcsse3200/2023-studio-1/assets/98884418/185f513f-f48b-44eb-8488-a09b1d24b992)


## Observing spawning
**Spawning and time system integration**

* Spawning for hostile fauna only begins once the hostile quest is completed.
* Passive fauna spawning occurs periodically from the beginning of the game. Refer to the [animal wiki](https://github.com/UQcsse3200/2023-studio-1/wiki/Alien-Fauna-%E2%80%90-Passive/) for exact details on each animals spawning behaviour. Animals spawn semi-randomly on traversable tiles throughout the map. Spawning cycles span days, so it is recommended to speed up the in game time to observe spawning at a faster rate.

