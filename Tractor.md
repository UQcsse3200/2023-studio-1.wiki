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

The programming decisions made in implementing the tractor entity reflect an organised and thoughtful approach. By adhering to the ECS model, the codebase gains modularity and maintainability. The tractor is an entity composed of various distinct components. This separation facilitates easier debugging and expansion of functionalities. The codebase for tractor can be found in the tractorFactory.java. 


## Design Decisions

By integrating the tractor animations and appearance within the guidelines, the design maintains its integrity while ensuring a visually appealing experience. Additionally, the player-tractor interaction mechanisms, such as the ability to enter and control the tractor, align with intuitive gameplay and furthers the immersion of the user. 