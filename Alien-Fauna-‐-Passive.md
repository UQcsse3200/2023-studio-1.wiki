# Passive Fauna
Animals were added to the game to flesh out the farming theme and add an extra layer of complexity to achieving the win condition e.g., taming, killing animals to get resources to further oxygenate the planet. Animals are NPCs which do not attack the player and exhibit different behaviours. Animals can produce resources and do work for the player while they're alive and will drop resources on death.

From an implementation perspective, most of the animals have very similar code, so if you want to see how to implement and spawn your own animals into the game look at the NPCFactory, AnimalAnimationController and ForestGameArea classes and the /source/core/assets/images/animals directory. Just follow what has been done for existing animals and you should be good.

## Passive Species
### Galactic Grazer
The Galactic Grazer is the most common animal species found on the planet. 

<img width="246" alt="image" src="https://github.com/UQcsse3200/2023-studio-1/assets/98884418/c5a6f167-f1bf-4cdb-afca-d8fc7c36e5e1">

A martian-green colour palette was chosen to emphasise the alien planet theme.

[Source of pre-edited sprite](https://cupnooble.itch.io/sprout-lands-asset-pack)

**Spawning**
* Spawns every day between 12pm and 4pm

**Characteristics**
* Wanders
* Is tameable. Once tamed, will drop twice as much fertiliser and will drop milk once fed.
* Drops beef on death
* Drops fertiliser once tamed
<img width="75" alt="image" src="https://github.com/UQcsse3200/2023-studio-1/assets/98884418/a139d2a2-dcc9-4618-8f8f-93e0b4a4fd1f">


**Favourite Food**:
[Ear of Cosmic Cob](Plant-Properties-and-Types#cosmiccob)


### Astrocluck
The Astrocluck is the other common animal species found on the planet. Chickens are skittish and will run from you.

<img width="178" alt="image" src="https://github.com/UQcsse3200/2023-studio-1/assets/98884418/aaf77ab3-ba84-47b0-87d1-3e2a0213e674">

Bright colours were chosen for the chicken as to make it easy to see when it is running away from the player. It also matches the primary colour palette of the game to ensure aesthetic cohesion.

[Source of pre-edited sprite](https://cupnooble.itch.io/sprout-lands-asset-pack)

**Spawning**
* Spawns every 2 days between 8am and 12pm

**Characteristics**
* Wanders
* Is tameable. Once tamed, will lay twice as many eggs and will drop golden eggs once fed.
* Drops chicken on death
* Runs away from player
* Lays eggs when tamed
<img width="75" alt="image" src="https://github.com/UQcsse3200/2023-studio-1/assets/98884418/419ca31e-ced0-4741-98b3-c46b8a8728e5">


**Favourite Food**:
[Hammer Flower](Plant-Properties-and-Types#hammerplant)


### Astrolotl
The Astrolotl is the player's primary companion and is the easiest animal to tame. They are rare, so make sure to keep them safe.

<img width="176" alt="image" src="https://github.com/UQcsse3200/2023-studio-1/assets/98884418/57bdfa44-ad0a-4a78-b750-4934e06f5195">

The purple sprite variant was chosen as to match the player character and make it evident to the player that the astrolotl is a friend.

[Source of sprite](https://pop-shop-packs.itch.io/axolotl-pixel-asset-pack)

**Spawning**
* Spawns once every 10 days at 12am

**Characteristics**
* Wanders
* Follows the player
* Is tameable
* Feeding the Astrolotl will cause it to release oxygen into the atmosphere

**Favourite Food**:
[Nightshade Berry](Plant-Properties-and-Types#deadlynightshade)