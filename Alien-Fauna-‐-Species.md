Animals were added to the game to flesh out the farming theme and add an extra layer of complexity to achieving the win condition e.g., taming, killing animals to get resources to further oxygenate the planet. Animals are NPCs which do not attack the player and exhibit different behaviours. Animals can produce resources and do work for the player while they're alive and will drop resources on death.

From an implementation perspective, most of the animals have very similar code, so if you want to see how to implement and spawn your own animals into the game look at the NPCFactory, AnimalAnimationController and ForestGameArea classes and the /source/core/assets/images/animals directory. Just follow what has been done for existing animals and you should be good.

## Behaviours
To add novelty and mimic natural wild animal behaviours, animals in the game exhibit different types of behaviours and switch states depending on the situation. Behaviours are implemented as tasks that can be added to the AITaskComponent. Details on how to use this to implement your own behaviours can be found [here](AI). The behaviours are listed below in order of **increasing** priority (i.e., Interested is higher than Wandering).

### Wandering
Wandering is the most basic type of behaviour animals may exhibit, animals in a wandering state move around a certain position at a regular speed with no clear goal.

### Running Away
Running Away is a behaviour in which the animal actively moves away from a player who gets too close. The animal will continue this behaviour until the animal is out of range of the player. This will make tasks such as taming more difficult as the animal will be harder to approach.

### Interested
Interested is a behaviour in which the animal is curious about the player or more specifically, the item they are holding. Players may use certain items to cause animals to approach them.

### Following player
The behaviour entails the animal following the player if the player is within a specified distance and not obstructed. The animal will stop following and begin wandering about the player once they reach a certain distance as to not crowd the player.

### Panic
An animal enters a state of panic when they take damage. Animals run erratically for a certain duration and afterwards, they calm down and return to their default behaviour.

## Taming
Taming is a mechanic in which a wild animal may be tamed by the player. Once tamed, a green ring will appear around the animal. When tamed, the animal will then become the player's companion which will drop items that the player can use. Different animals drop different items at different rates.

An animal can be tamed by feeding them their **favourite food**. The player will need to figure out what food to feed the animal and this will encourage them to explore the various plants found in the [plant wiki](Plant-Properties-and-Types).

Certain animals are more difficult to tame. The taming mechanic uses a randomiser to determine if an animal gets tamed. However, to prevent unnecessary frustration due to bad luck, a hidden maximum feeding threshold is set. When this threshold is met, the animal is tamed regardless of the probability result. When tamed, the animal will provide additional features in the game. An indicator will also pop up to indicate that the animal has been tamed. 

Additional behaviours when the animals have been tamed: 
* **Follow the Player**: The animal will follow the player when the player is holding its favourite food and when the player is within a certain radius. The player can now lead tamed animals to a location of their choice e.g the player's farm, the location of player's fences/gates or just around then map. This provides a layer of character to the game, as the player now has a loyal companion/companions as they traverse around the map.  
* **Special Drops**: Animals will drop useful items that will help the player in the game. 

Example of tamed indicator:

<img width="120" alt="image" src="https://github.com/UQcsse3200/2023-studio-1/assets/98884418/4bfbe93c-1754-4dff-9dba-e23dd5f29500">

Some things that can be dropped by tamed animals: 
* Eggs
* Poop (fertiliser)


## Animal Species
### Galactic Grazer
The Galactic Grazer is the most common animal species found on the planet. 

<img width="246" alt="image" src="https://github.com/UQcsse3200/2023-studio-1/assets/98884418/c5a6f167-f1bf-4cdb-afca-d8fc7c36e5e1">

A martian-green colour palette was chosen to emphasise the alien planet theme.

[Source of pre-edited sprite](https://cupnooble.itch.io/sprout-lands-asset-pack)

**Characteristics**
* Wanders
* Is tameable
* Drops fertiliser once tamed
<img width="75" alt="image" src="https://github.com/UQcsse3200/2023-studio-1/assets/98884418/a139d2a2-dcc9-4618-8f8f-93e0b4a4fd1f">


**Favourite Food**:
[Heirloom Mars Tomatoes](Plant-Properties-and-Types#heirloom-mars-tomatoes)


### Astrocluck
The Astrocluck is the other common animal species found on the planet. Chickens are skittish and will run from you.

<img width="178" alt="image" src="https://github.com/UQcsse3200/2023-studio-1/assets/98884418/aaf77ab3-ba84-47b0-87d1-3e2a0213e674">

Bright colours were chosen for the chicken as to make it easy to see when it is running away from the player. It also matches the primary colour palette of the game to ensure aesthetic cohesion.

[Source of pre-edited sprite](https://cupnooble.itch.io/sprout-lands-asset-pack)

**Characteristics**
* Wanders
* Is tameable
* Runs away from player
* Lays eggs when tamed
<img width="75" alt="image" src="https://github.com/UQcsse3200/2023-studio-1/assets/98884418/419ca31e-ced0-4741-98b3-c46b8a8728e5">


**Favourite Food**:
[Omicron Fire Breather](Plant-Properties-and-Types#omicron-fire-breather)


### Astrolotl
The Astrolotl is the player's primary companion and is the easiest animal to tame. They are rare, so make sure to keep them safe.

<img width="176" alt="image" src="https://github.com/UQcsse3200/2023-studio-1/assets/98884418/57bdfa44-ad0a-4a78-b750-4934e06f5195">

The purple sprite variant was chosen as to match the player character and make it evident to the player that the astrolotl is a friend.

[Source of sprite](https://pop-shop-packs.itch.io/axolotl-pixel-asset-pack)

**Behaviours**
* Wanders
* Follows the player
* Is tameable

**Favourite Food**:
[Cosmic Cob](Plant-Properties-and-Types#cosmic-cob)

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

The animations for all the animals currently are handled by the AnimalAnimationController. To add an animation to an animal using this controller, first [add the animation to the AnimationRenderComponent](Animations#adding-animations-to-the-game), then add an event listener for it in the `create` method and then create an accompanying method that calls `startAnimation` on the AnimationRenderComponent.

Here is an **example** of what a AnimalAnimationController's `create` method could look like with an accompanying `animateWalk` method.

```java
@Override
public void create() {
        entity.getEvents().addListener("walkStart", this::animateWalk);
    }

    void animateWalk() {
        animator.startAnimation("walk");
    }
```

In our code, each animation has both a left and right version to match the direction the animal is walking. To account for this in the code, each animation follows the naming scheme <animation_name>_<direction> where direction is left or right e.g., 'walk_right'. The animate methods that call the `startAnimation` on the AnimationRenderComponent in the AnimalAnimationController follow a certain pattern to accomodate this.

Here is the `animateRun` method.
```java
    void animateRun() {
        animator.startAnimation(RUN_PREFIX + "_" + direction);
        currentAnimation = RUN_PREFIX;
    }
```
A prefix (in this case RUN_PREFIX) is defined here as is the case cross all animation methods.`direction` is a variable that is set according to the direction the animal is moving and will update as needed. This design pattern was chosen as it reduces duplication (no need for left and right variation of method) and is simple to understand and replicate.

## Adding new Animal EntityTypes
Please read https://github.com/UQcsse3200/2023-studio-1/wiki/Save---Load-game

## Adding interactions with animals and other non-tile entities
Please read https://github.com/UQcsse3200/2023-studio-1/wiki/Interaction-with-non%E2%80%90tile-entities