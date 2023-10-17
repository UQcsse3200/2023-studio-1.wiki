There will be many types of plants in the game which can be harvested. Once harvested plants will drop items that a player can pick up and add to their inventory, which can later be consumed or used to aid them in other areas of the game.

# Plant Properties

## Numerical Properties

| Effect | Type | Description | 
| --- | --- | --- |
| Current Health | Integer | If a plant's health reaches 0 it dies. Health can decrease due to receiving damage from other entities in the game. Health increases on plant growth, or can be increased if the player uses growth-purpose consumables on the plant. |
| Maximum Health | Integer | Represents the maximum health that a plant has at each stage of growth. |
| Ideal Water Level | Float between 0 and 2 | The ideal water level will determine the growth rate of the plant, depending on the water level of the tile the plant is placed on. |
| Current Age | Float | Starts at 0 when a seedling is first planted onto a tile on the map. Every 6 minutes (half day) the age is incremented by 0.5. The age will be used to keep track of how many in game days the plant has been alive. |
| Adult Lifespan | Integer | The number of cycles a plant can exist at the Adult Growth Stage before its Growth Stage is changed to **6 Decaying**. |


## Area of Effect
Plants may hold the following properties depending on their type, which cast an effect on objects within their radius.

| Effect | Description |
| --- | --- |
| Decay/Dead | Triggered when a plant is decaying or dead. This effect decreases the health of all plants near the decaying or dead plant. This encourages the player to remove dead and decaying plants. |
| Health | Triggered by adult **REPAIR** type plants. This effect increases the health of plants, animals, and the player when they are near the REPAIR plant. |
| Eat | Triggered by adult **DEFENCE** type plants. This effect allows the **DEFENCE** plant to eat any animals that are near it. There is a cool down period after eating an animal. |
| Poison | Triggered by adult **DEADLY** type plants. This effect damages the health of the player or animals when they come near it. |


## Growth Stage
A plant has 6 stages of growth each represented by an integer. At each stage the plant has a percentage of the maximum health of the fully grown plant.

| Stage | Description | Maximum Health |
| --- | --- | --- |
| Seedling | Initial stage of a plant. Can be planted on the tile. | 5% |
| Sprout | A plant in the first stages of growth. Not harvestable. | 10% |
| Juvenile | The plant is showing signs of growth. | 30% |
| Adult | The plant is fully grown and is harvestable. The plant will no longer grow at this stage. When harvested the plant will drop its items. Plants can stay at this stage depending on their adult lifespan. | 30% |
| Decaying | Reached after the plant has exhausted their adult lifespan |  Health is reduced by 10% every 3 minutes |
| Dead | the plant's health reaches 0 after decay. The plant is no longer harvestable and can only be removed from the tile or will disappear. | 0 |

Growth will be determined by the type of plant and the state of the tile at which it is placed. When a plant meets the requirements to grow, a method is called to increase the growth stage to the subsequent growth level. The maximum health and plant texture will also be updated according to the new level.  The method is called once every one in-game day.


## Harvest Drops
Once reaching the adult growth stage, plants will have the ability to drop items that will benefit the player. The mechanism for items being dropped will vary based on the type of plant. **FOOD**, **HEALTH**, and **DEADLY** plant types will drop items on harvest. **REPAIR** and **PRODUCTION** plant types will drop items at regular time intervals. 


# Plant Types
There are a total of 6 different plants. 


## cosmicCob
A special variety of corn with purple leaves and fantastic multicoloured cobs. The fruit from this plant is essential for sustaining human life
on this harsh planet.


| Property | Value |
| --- | --- |
| Name | cosmicCob |
| Type | FOOD |
| Description | A nutritious snack with everything a human needs to survive, the local fauna won’t touch it though. Suspiciously high in protein and fat… |
| Ideal Water Level | 1 |
| Adult Lifespan | 3 |
| Maximum Health | 200 |

![corn_set](https://github.com/UQcsse3200/2023-studio-1/assets/110513715/1db88c4b-ab32-4cda-9436-87eb2331e7db)
![image](https://github.com/UQcsse3200/2023-studio-1/assets/110513715/2b7169ad-a0b2-4aac-9d64-a42fbceffb55)


## aloeVera
Aloe Vera produces a healing gel that serves as a remedy for various health issues. The healing gel can be applied to humans and plants to restore
lost health.

| Property | Value |
| --- | --- |
| Name | aloeVera |
| Type | HEALTH |
| Description | A unique plant that once ground down to a chunky red paste can be used to heal significant wounds, it’s a miracle! |
| Ideal Water Level | 1.2 |
| Adult Lifespan | 5 |
| Maximum Health | 150 |

![aloevera_set](https://github.com/UQcsse3200/2023-studio-1/assets/110513715/7e4ad71a-0757-4ad7-851c-b0689adfcdd8)
![image](https://github.com/UQcsse3200/2023-studio-1/assets/110513715/f69620b7-3711-409f-97f0-305f87131506)


## hammerPlant


| Property | Value |
| --- | --- |
| Name | hammerPlant |
| Type | REPAIR |
| Description | A useful plant resembling a hand holding a hammer that repairs the other nearby plants, maybe they were friends! |
| Ideal Water Level | 0.7 |
| Adult Lifespan | 7 |
| Maximum Health | 250 |

![hammer_set](https://github.com/UQcsse3200/2023-studio-1/assets/110513715/a643cf4e-d98d-4ad7-9d7f-ab5b4e09f5a5)
![image](https://github.com/UQcsse3200/2023-studio-1/assets/110513715/0dea7e89-5153-496a-9f73-55e6d2feca75)


## spaceSnapper
Once this plant reaches maturity it will try to eat any animal that comes in its path. Luckily is hates the taste of humans. 


| Property | Value |
| --- | --- |
| Name | spaceSnapper |
| Type | DEFENCE |
| Description | A hangry plant that will gobble any nasty pests nearby. Keep small pets and children out of snapping distance! |
| Ideal Water Level | 0.5 |
| Adult Lifespan | 15 |
| Maximum Health | 300 |

![venus_set](https://github.com/UQcsse3200/2023-studio-1/assets/110513715/7c4cd490-91ed-45f0-b439-6ccc4f60e05e)
![image](https://github.com/UQcsse3200/2023-studio-1/assets/110513715/e8537eeb-6442-459f-9e04-67073927d846)


## atomicAlgae

Name: Atmoic Algae


| Property | Value |
| --- | --- |
| Name | atomicAlgae |
| Type | PRODUCTION |
| Description | A highly efficient oxygen-producing plant. |
| Ideal Water Level | 1.5 |
| Adult Lifespan | 4 |
| Maximum Health | 100 |

![waterweed_set](https://github.com/UQcsse3200/2023-studio-1/assets/110513715/fd4f2666-8696-4a1d-8cbc-3f5298452cce)
![image](https://github.com/UQcsse3200/2023-studio-1/assets/110513715/d0394727-7b8f-4752-ad58-f60a616cadab)


## deadlyNightshade
Once this plant reaches maturity it will poison any animal that comes too close. The berries it produces are highly poisonous to humans but not the
aliens native to the planet. Be sure to have some Aloe Vera gel handy if you plan on collecting some berries!


| Property | Value |
| --- | --- |
| Name | deadlyNightShade |
| Type | DEADLY |
| Description | Grows deadly poisonous berries. |
| Ideal Water Level | 1 |
| Adult Lifespan | 2 |
| Maximum Health | 130 |

![belladona_set](https://github.com/UQcsse3200/2023-studio-1/assets/110513715/db53b3e7-d309-4e30-a591-69f6e472cc94)
![image](https://github.com/UQcsse3200/2023-studio-1/assets/110513715/2087a70b-f471-4372-b289-9f126e0e1140)


## Destroy Animation
![plant_destroy](https://github.com/UQcsse3200/2023-studio-1/assets/110513715/ee176f5b-0d05-4e0d-8d8b-5c9e725be8de)
![plant_destroy](https://github.com/UQcsse3200/2023-studio-1/assets/110513715/1fda94b0-337a-4fc7-8f1e-600483651299)



## Original Plant Designs - from Team 6
![Corn](https://github.com/UQcsse3200/2023-studio-1/assets/58474871/7e85252d-1cd2-4c73-ae30-704ba7fe6fa2)
![Aloe](https://github.com/UQcsse3200/2023-studio-1/assets/58474871/306d7780-4422-47d1-baad-8214e7d57ef8)
![Hammer](https://github.com/UQcsse3200/2023-studio-1/assets/58474871/e1e9128b-2a9c-4783-af3f-fc545ff92465)
![VenusTrap](https://github.com/UQcsse3200/2023-studio-1/assets/58474871/4f0cb63f-a82f-47c6-a833-42522a9b3a1f)
![waterweed](https://github.com/UQcsse3200/2023-studio-1/assets/58474871/6d3bc7a5-a898-420b-a528-9a56e08bbf9c)
![belladonna](https://github.com/UQcsse3200/2023-studio-1/assets/58474871/e1ac8acd-c0cb-469c-9da2-6498af8ca5b9)


