# Tractor
Allows user to efficiently harvest crops, hoe the ground and traverse the map. All designs were made by Team 1 and DJ Khaled. Below are the base sprites used when not moving. The other animations will be shown when they trigger, i.e. movement based animations will be in the keybinds.

<img src="https://github.com/UQcsse3200/2023-studio-1/blob/main/assets/wiki/tractor/stop_down_normal.gif" width="100" />

<img src="https://github.com/UQcsse3200/2023-studio-1/blob/main/assets/wiki/tractor/stop_left_normal.gif" width="100" />

<img src="https://github.com/UQcsse3200/2023-studio-1/blob/main/assets/wiki/tractor/stop_right_normal.gif" width="100" />

<img src="https://github.com/UQcsse3200/2023-studio-1/blob/main/assets/wiki/tractor/stop_up_normal.gif" width="100" />

## Keybinds
* W - Traverse up (North)
<img src="https://github.com/UQcsse3200/2023-studio-1/blob/main/assets/wiki/tractor/move_up_normal.gif" width="100" />

<img src="https://github.com/UQcsse3200/2023-studio-1/blob/main/assets/wiki/tractor/move_up_tilling.gif" width="100" />

<img src="https://github.com/UQcsse3200/2023-studio-1/blob/main/assets/wiki/tractor/move_up_harvesting.gif" width="100" />  

* A - Traverse left (West)
<img src="https://github.com/UQcsse3200/2023-studio-1/blob/main/assets/wiki/tractor/move_left_normal.gif" width="100" />

<img src="https://github.com/UQcsse3200/2023-studio-1/blob/main/assets/wiki/tractor/move_left_tilling.gif" width="100" />

<img src="https://github.com/UQcsse3200/2023-studio-1/blob/main/assets/wiki/tractor/move_left_harvesting.gif" width="100" />  

* S - Traverse down (South)
<img src="https://github.com/UQcsse3200/2023-studio-1/blob/main/assets/wiki/tractor/move_down_normal.gif" width="100" />

<img src="https://github.com/UQcsse3200/2023-studio-1/blob/main/assets/wiki/tractor/move_down_tilling.gif" width="100" />

<img src="https://github.com/UQcsse3200/2023-studio-1/blob/main/assets/wiki/tractor/move_down_harvesting.gif" width="100" />  

* D - Traverse right (East)
<img src="https://github.com/UQcsse3200/2023-studio-1/blob/main/assets/wiki/tractor/move_right_normal.gif" width="100" />

<img src="https://github.com/UQcsse3200/2023-studio-1/blob/main/assets/wiki/tractor/move_right_tilling.gif" width="100" />

<img src="https://github.com/UQcsse3200/2023-studio-1/blob/main/assets/wiki/tractor/move_right_harvesting.gif" width="100" />  

* F - To get in / out of the tractor (To enter the tractor you need to be within 5 units of the tractor
* Spacebar - to honk 
* T - Turns on the [headlights](https://github.com/UQcsse3200/2023-studio-1/wiki/Lighting-system#conelightcomponent) on the tractor
* 1 - Normal mode (Does not interact with any tools)
* 2 - Harvesting mode (Harvest crops in a 2x1 area)
* 3 - Tilling mode (Tills the ground in a 2x1 area)

## Programming Decisions

The programming decisions made in implementing the tractor entity reflect an organised and thoughtful approach. By adhering to the [ECS](https://github.com/UQcsse3200/2023-studio-1/wiki/Entity-Component-System-(ECS)) model, the codebase gains modularity and maintainability. The tractor is an entity composed of various distinct components. This separation facilitates easier debugging and expansion of functionalities. The code base for tractor can be found in the tractorFactory.java. It also follows the same basic framework / layout of files and functions as the player does, consisting of a [KeyboardInputComponent](https://github.com/UQcsse3200/2023-studio-1/wiki/Input-Handling-Overview), Action based component and [AnimationsControllerComponent](https://github.com/UQcsse3200/2023-studio-1/wiki/Animations) to name some of the similarities between the entities. This allows anyone who is familiar with the base player and how that entity functions to quickly understand and begin to add to the tractor.


## Design Decisions

By integrating the tractor animations and appearance within the guidelines, the design maintains its integrity while ensuring a visually appealing experience. Additionally, the player-tractor interaction mechanisms, such as the ability to enter and control the tractor, align with intuitive gameplay and furthers the immersion of the user. 