# Introduction

The player's inventory system lies at the heart of our game, a dynamic feature heavily inspired by the likes of Stardew Valley and Minecraft. Serving as a central hub for managing a diverse array of items, the inventory offers players a seamless and immersive experience. Its significance cannot be overstated, as it empowers players to navigate the challenges of an alien world, where farming and defense against extraterrestrial threats intertwine. By orchestrating the inventory to accommodate various functionalities and fostering an intuitive user experience, we aim to elevate the gameplay to new heights.

# Inspirations and User Interface 
## Inspirations 
The design of my game's user inventory draws inspiration from two iconic titles, Minecraft and Stardew Valley, incorporating elements that contribute to a seamless and engaging user experience. From Minecraft, the inventory system takes cues in terms of its grid-based layout and the concept of managing a diverse array of items. Just like in Minecraft, players can efficiently organize and access their collected items within a grid, providing a sense of order and control. Stardew Valley, on the other hand, influences the more intricate aspects of inventory management, including the ability to interact with items and detailed tooltips. Much like Stardew Valley, my game's inventory system prioritizes user-friendliness, allowing players to hover over items for essential information and interact with them effortlessly. By blending these inspirations, my game's inventory design aims to strike a balance between accessibility and depth, ensuring that players can easily navigate their inventories while still enjoying the complexity and richness of item management found in these beloved titles.
## User Interface Design 
The following designs are inspired by both the Minecraft and Stardew valley inventory interface designs.  It draws upon some of the best elements of both and was created in accordance to our games design guidelines.  

**Toolbar UI Design**

The toolbar has a sleek brown colouring with the hotkey labels nicely faded into the design in order to not draw attention away from the items in the toolbar or obstruct the players view of said items.  It is a pretty standard design but still complements the rest of the games aesthetic.
 
![toolbar](https://github.com/UQcsse3200/2023-studio-1/blob/014ea56103446c9d44cc8e0e4715ef83f0eedeb8/assets/wiki/Toolbar.png)

**Inventory UI Design** 

The design of the full inventory follows suit from the tool bar. It is broken up into three distinct rows of 10 which was found to be the most logical and easy to navigate through our in team testing. It again follows the same clean colouring that matches with the games aesthetic.  

![inventory](https://github.com/UQcsse3200/2023-studio-1/assets/140460517/c94d9b79-60ae-41fd-b73c-e201fd955717)



# Sprint One Implementation 
## Features Implemented
- **Basic UI**: A fundamental user interface was created to represent the players inventory and toolbar which are implemented through the `ToolbarDisplay` and `InventoryDisplay` components. These extend the games base `UI Component` and utilise lidGDX's built in `Window`, Table` and `Stack` classes in order to create the user interface. 
- **Inventory Backend**: Through the use of the `Inventory Component` class which is an extension of the base `Component` class, the inventory was implemented as a java `ArrayList` that contains objects of the `Entity` class. Basic methods such as getInventory, addItem, removeItem etc have been implemented 
- **Backend Tests**: A test suite that covers the basic functionality of the inventory has been implemented so that the basic backend functionalities can be tested. These were implemented through the use of basic Junit tests. 

## Sprint One User Interface
Below shows the user interface as of the end of sprint one for the toolbar and for the inventory.  This interface will be the basis used to make srue functionality is working correctly and subject to refinement during the last sprint to sharpen up the user interface to more closely align to the design show above. 

**Sprint 1 Toolbar User Interface**
As can be seen below the sprint one toolbar user interface only includes the slots for the items t be held in. Furthermore, it does not have any labels for the hotkeys to shows the player which item slot each key corresponds to. 
![toolbar](https://github.com/UQcsse3200/2023-studio-1/blob/fb63d487835a54092ee1585dfb2c30f1fe2ba076/assets/wiki/current_inventory.png)

**Sprint 1 Inventory User Interface**
The inventory follows the same conventions as the toolbar, not being able to house any item images in the sprint one version. 
![inventory](https://github.com/UQcsse3200/2023-studio-1/blob/fb63d487835a54092ee1585dfb2c30f1fe2ba076/assets/wiki/current_inventory2.png)

## Missing Functionality
There is a lot of inventory functionality that was missing during the first sprint version of the player inventory.  The reason for this was due to a number of factors, the biggest of which being: Difficulty in understanding how to create the user interface and reduction of the team size due to members dropping the course. Therefore, it is vital that within sprint two that the remaining functionality of the inventory is implemented this includes but is not limited to:
- **Displaying Items**: Items should be displayed in the inventory and in the toolbar once they have been collected by the player
- **Picking Up Items**: When a player collides with an item on the map it should be added to their next available inventory slot 
- **Displaying Item Count**: Items of the same type should stack and this number should be visible in the inventory and or toolbar 
- **Rearranging Items**: Items should be able to be re arranged in the toolbar and within the inventory
- **Toolbar Hotkey Labeling**: The toolbar hotkey labels should be visible so that the player knows which hot keys correspond to which slots in the toolbar 
- ***Hotkey Item Selection***: When a item is selected using the hotkeys, they should see that slot in the toolbar be visually selected to that they know which item they are selecting
- **Generic Inventory**: The inventory itself should be generalised so that other entities besides the player are able to have an inventory, opening the door for shops and customisable animals and vehicles etc
- **Drag and Drop Items**: Items should be able to be dragged and dropped into the inventory as well as having the ability to rearrange via drag and drop within the inventory 

The next sprint should be sued to add these additional functionalities to the inventory so that it can be completed and working effectively within the broader game. 

# Sprint Two Implementation
## Features Implementation
Within the second sprint the inventory functionality and user interface was refined to its full functionality, the following features were effectively implemented:
- **Displaying Items**: 
- **Picking Up Items**: 
- **Displaying Item Count**: 
- **Rearranging Items**: 
- **Toolbar Hotkey Labeling**: 
- ***Hotkey Item Selection***: 
- **Generic Inventory**: 
- **Drag and Drop Items**: 

##Sprint Two User Interface
The user interface for the second sprint refines that of the first in terms of the functionality and features added.  The player is now able to see the items in their inventory as well as their toolbar.

# UML Diagram
This diagram outlines all of the major relationship between the objects that make up the inventory system as a whole, showing how they interact and extend each other. 
![View the UML Diagram here](https://github.com/UQcsse3200/2023-studio-1/blob/404ab5903dc7d9791eaba8d052764ce983c007f3/assets/wiki/uml%20diagram%20for%20inventory%20team%20(2).png)

# Usage 

The player's inventory system lies at the heart of our game, a dynamic feature heavily inspired by the likes of Stardew Valley and Minecraft. Serving as a central hub for managing a diverse array of items, the inventory offers players a seamless and immersive experience. Its significance cannot be overstated, as it empowers players to navigate the challenges of an alien world, where farming and defense against extraterrestrial threats intertwine. By orchestrating the inventory to accommodate various functionalities and fostering an intuitive user experience, we aim to elevate the gameplay to new heights.

# Testing Plan 

The player's inventory system lies at the heart of our game, a dynamic feature heavily inspired by the likes of Stardew Valley and Minecraft. Serving as a central hub for managing a diverse array of items, the inventory offers players a seamless and immersive experience. Its significance cannot be overstated, as it empowers players to navigate the challenges of an alien world, where farming and defense against extraterrestrial threats intertwine. By orchestrating the inventory to accommodate various functionalities and fostering an intuitive user experience, we aim to elevate the gameplay to new heights.

# Future Development 

The player's inventory system lies at the heart of our game, a dynamic feature heavily inspired by the likes of Stardew Valley and Minecraft. Serving as a central hub for managing a diverse array of items, the inventory offers players a seamless and immersive experience. Its significance cannot be overstated, as it empowers players to navigate the challenges of an alien world, where farming and defense against extraterrestrial threats intertwine. By orchestrating the inventory to accommodate various functionalities and fostering an intuitive user experience, we aim to elevate the gameplay to new heights.










