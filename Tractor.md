# Tractor
Allows user to efficiently harvest crops, hoe the ground and traverse the map. 

![image](https://github.com/UQcsse3200/2023-studio-1/assets/121588258/c331fa5d-71b8-4073-9a91-3564f5c69b09)



## Keybinds
* W - Traverse up (North)
* A - Traverse left (West)
* S - Traverse down (South)
* D - Traverse right (East)

* F - To get in / out of the tractor (To enter the tractor you need to be within 5 units of the tractor
* Spacebar - to honk 
* 1 - Normal mode (Does not interact with any tools)   //TO BE IMPLEMENTED
* 2 - Harvesting mode (Harvest crops in a 3x1 from the front of the tractor) //TO BE IMPLEMENTED
* 3 - Tilling mode (Tills the ground in a 3x1 from the back of the tractor) //TO BE IMPLEMENTED

## Programming Decisions
Used an ECS approach that works in a way similar to the player entity, having components that handle actions, animations and inputs.

## Design Decisions
Ensure the tractor conforms with  the design committee guidelines whilst enhancing the visual appeal of the game