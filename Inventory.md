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
- ***Basic UI***: A fundamental user interface was created to represent the players inventory and toolbar which are implemented through the `ToolbarDisplay` and `InventoryDisplay` components. These extend the games base `UI Component` and utilise lidGDX's built in `Window`, Table` and `Stack` classes in order to create the user interface. 
- ***Inventory Backend***: Through the use of the `Inventory Component` class which is an extension of the base `Component` class, the inventory was implemented as a java `ArrayList` that contains objects of the `Entity` class. Basic methods such as getInventory, addItem, removeItem etc have been implemented 
- ***Backend Tests***: A test suite that covers the basic functionality of the inventory has been implemented so that the basic backend functionalities can be tested. These were implemented through the use of basic Junit tests. 

## User Interface
Below shows the user interface as of the end of sprint one for the toolbar and for the inventory.  This interface will be the basis used to make srue functionality is working correctly and subject to refinement during the last sprint to sharpen up the user interface to more closely align to the design show above. 

**Sprint 1 Toolbar User Interface**

As can be seen below the sprint one toolbar user interface only includes the slots for the items t be held in. Furthermore, it does not have any labels for the hotkeys to shows the player which item slot each key corresponds to. 
![toolbar](https://github.com/UQcsse3200/2023-studio-1/blob/fb63d487835a54092ee1585dfb2c30f1fe2ba076/assets/wiki/current_inventory.png)

**Sprint 1 Inventory User Interface**

The inventory follows the same conventions as the toolbar, not being able to house any item images in the sprint one version. 
![inventory](https://github.com/UQcsse3200/2023-studio-1/blob/fb63d487835a54092ee1585dfb2c30f1fe2ba076/assets/wiki/current_inventory2.png)

## Missing Functionality
There is a lot of inventory functionality that was missing during the first sprint version of the player inventory.  The reason for this was due to a number of factors, the biggest of which being: Difficulty in understanding how to create the user interface and reduction of the team size due to members dropping the course. Therefore, it is vital that within sprint two that the remaining functionality of the inventory is implemented this includes but is not limited to:
- ***Displaying Items***: Items should be displayed in the inventory and in the toolbar once they have been collected by the player
- ***Picking Up Items***: When a player collides with an item on the map it should be added to their next available inventory slot 
- ***Displaying Item Count***: Items of the same type should stack and this number should be visible in the inventory and or toolbar 
- ***Rearranging Items***: Items should be able to be re arranged in the toolbar and within the inventory
- ***Toolbar Hotkey Labeling***: The toolbar hotkey labels should be visible so that the player knows which hot keys correspond to which slots in the toolbar 
- ***Hotkey Item Selection***: When a item is selected using the hotkeys, they should see that slot in the toolbar be visually selected to that they know which item they are selecting
- ***Generic Inventory***: The inventory itself should be generalised so that other entities besides the player are able to have an inventory, opening the door for shops and customisable animals and vehicles etc
- ***Drag and Drop Items***: Items should be able to be dragged and dropped into the inventory as well as having the ability to rearrange via drag and drop within the inventory 

The next sprint should be sued to add these additional functionalities to the inventory so that it can be completed and working effectively within the broader game. 

# Sprint Two Implementation
## Features Implementation
Within the second sprint the inventory functionality and user interface was refined to its full functionality, the following features were effectively implemented:
- ***Displaying Items***: Items within the inventory can now be seen displayed in the toolbar and inventory UI components specifically `ToolbarDisplay` and `InventoryDisplay`. This new display also comes with the addition of a new class used to hold information regarding item in the inventory that being `ItemSlot`, which is an extension of the `Stack` class.  Meaning it is possible to stack multiple images and label into and onto an instance of `ItemSlot`.  
- ***Picking Up Items***: Now once a player collides with an item that is on the map, they item will disappear and appear in the next empty slot of the player's inventory. This was implemented through the addition of a new class `itemPickupComponent` created by the items teams that places the item inside the `InventoryCompoennt` via the addItem method. 
- ***Displaying Item Count***: Once items are within the inventory the player is able to stack them onto of each other automatically and the count for each item is displayed as a `label` to the bottom right of that item. This was implemented by modifying the `ToolbarDisplay` and `InventoryDisplay` components to add the count `label` to the `ItemSlot` object representing the item so that it appears on the user interface. 
- ***Rearranging Items***: ??????????????????????????????????????????
- ***Toolbar Hotkey Labeling***: The hotkey labeling is implemented similarly to the count labelling as in it is attached as a `label` object onto the `ItemSlot` object for each item in the toolbar, in order to allow the player to understand what they are selecting.
- ***Hotkey Item Selection***: Now when the player presses one of the hotkeys the specific cell in the table corresponding to that hotkey will be highlighted. 
- ***Drag and Drop Items***: ??????????????????????????????????????????
- ***Improved Testing:*** ???????????????????????????????????????????

## User Interface
The user interface for the second sprint refines that of the first in terms of the functionality and features added.  The player is now able to see the items in their inventory as well as their toolbar when they pick them up by colliding with them. The player can see what items are selected within the toolbar, the item count as well as the hotkey numbering.  

**Sprint 2 Toolbar User Interface**

As can be seen below the sprint one toolbar user interface only includes the slots for the items t be held in. Furthermore, it does not have any labels for the hotkeys to shows the player which item slot each key corresponds to. 
![toolbar](https://github.com/UQcsse3200/2023-studio-1/blob/fb63d487835a54092ee1585dfb2c30f1fe2ba076/assets/wiki/current_inventory.png)

**Sprint 2 Inventory User Interface**

The inventory follows the same conventions as the toolbar, not being able to house any item images in the sprint one version. 
![inventory](https://github.com/UQcsse3200/2023-studio-1/blob/fb63d487835a54092ee1585dfb2c30f1fe2ba076/assets/wiki/current_inventory2.png)

**Sprint 2 User Interface Demo**
The inventory follows the same conventions as the toolbar, not being able to house any item images in the sprint one version. 
![inventory](https://github.com/UQcsse3200/2023-studio-1/blob/fb63d487835a54092ee1585dfb2c30f1fe2ba076/assets/wiki/current_inventory2.png)

# UML Diagram
This diagram outlines all of the major relationship between the objects that make up the inventory system as a whole, showing how they interact and extend each other. 
![View the UML Diagram here](https://github.com/UQcsse3200/2023-studio-1/blob/404ab5903dc7d9791eaba8d052764ce983c007f3/assets/wiki/uml%20diagram%20for%20inventory%20team%20(2).png)

# Usage 

The player's inventory system lies at the heart of our game, a dynamic feature heavily inspired by the likes of Stardew Valley and Minecraft. Serving as a central hub for managing a diverse array of items, the inventory offers players a seamless and immersive experience. Its significance cannot be overstated, as it empowers players to navigate the challenges of an alien world, where farming and defense against extraterrestrial threats intertwine. By orchestrating the inventory to accommodate various functionalities and fostering an intuitive user experience, we aim to elevate the gameplay to new heights.

# Testing Plan 

The player's inventory system lies at the heart of our game, a dynamic feature heavily inspired by the likes of Stardew Valley and Minecraft. Serving as a central hub for managing a diverse array of items, the inventory offers players a seamless and immersive experience. Its significance cannot be overstated, as it empowers players to navigate the challenges of an alien world, where farming and defense against extraterrestrial threats intertwine. By orchestrating the inventory to accommodate various functionalities and fostering an intuitive user experience, we aim to elevate the gameplay to new heights.

# Future Development 

The player's inventory system lies at the heart of our game, a dynamic feature heavily inspired by the likes of Stardew Valley and Minecraft. Serving as a central hub for managing a diverse array of items, the inventory offers players a seamless and immersive experience. Its significance cannot be overstated, as it empowers players to navigate the challenges of an alien world, where farming and defense against extraterrestrial threats intertwine. By orchestrating the inventory to accommodate various functionalities and fostering an intuitive user experience, we aim to elevate the gameplay to new heights.


------------------------------------------------------------------------------------------------------------------------------------------------

# Introduction

The player's inventory system lies at the heart of our game, a dynamic feature heavily inspired by the likes of Stardew Valley and Minecraft. Serving as a central hub for managing a diverse array of items, the inventory offers players a seamless and immersive experience. Its significance cannot be overstated, as it empowers players to navigate the challenges of an alien world, where farming and defense against extraterrestrial threats intertwine. By orchestrating the inventory to accommodate various functionalities and fostering an intuitive user experience, we aim to elevate the gameplay to new heights.

# Inventory Features

At the core of the inventory lies an ensemble of compelling features. Our hotbar selection mechanism grants players swift access to their most crucial tools and items using efficient hotkeys, enabling them to respond promptly to changing situations. Additionally, the inventory system embraces the idea of item stacking, allowing players to efficiently manage and conserve space by stacking multiple identical items within a single inventory slot. This feature enhances player engagement and streamlines inventory management. Moreover, the inventory can house a diverse array of item types, ranging from indispensable tools to precious crops and enigmatic alien flora, thereby creating a multifaceted gameplay experience. The system's versatility extends to item interactions, enabling players to deploy items, equip gear, consume resources, and strategically drop items, fostering dynamic decision-making within the game's ecosystem. Furthermore, the ability to sort and rearrange items in the inventory fosters a sense of organization and empowers players to tailor their inventory layout to their individual preferences. 

# Sequence Diagram for Inventory System 
The following sequence diagram describes the relationship between the entities and classes for this system, these are the `InventoryComponent`, `Entity`, `KeyboardPlayerInputComponent`, `TouchPlayerInputComponent`, `Player`, `PlayerActions`, `ItemSlot`,  `InventoryDisplay`, `ToolbarDisplay` and `PlayerFactory`.  

# UML Diagram for Inventory System 
The following UML diagram describes the relationships and interactions between the different components used in order to implement the players inventory.  It describes the relationships between the `InventoryComponent`, `Entity`, `KeyboardPlayerInputComponent`, `TouchPlayerInputComponent`, `Player`, `PlayerActions`, `ItemSlot`,  `InventoryDisplay`, `ToolbarDisplay` and `PlayerFactory`.  

[View the UML Diagram here](https://github.com/UQcsse3200/2023-studio-1/blob/a0dae48bfddd3b5d74ca28a8006964a316b2185e/assets/wiki/uml%20diagram%20for%20inventory%20team%20(1).png)

# UI Design Inspirations
Our inventory's user interface (UI) design derives inspiration from minimalist aesthetics that underscore clarity and user-friendliness. Embracing the power of iconography, the UI employs a visually appealing array of icons to represent items, creating an intuitive visual language that enhances the player experience. To ensure immediate accessibility, the hotbar finds prominence through its strategic placement at the bottom or top of the screen, allowing players to swiftly discern and select desired items. A key element of the UI's design is the implementation of tooltips, offering players insightful information about an item upon hovering over it, creating an immersive and informed interaction. The inventory adopts a grid-based layout reminiscent of iconic games like Minecraft, where players can visualize and interact with their collection of items in an organized and structured manner.

**Minecraft Inventory**

![minecraft inventory](https://github.com/UQcsse3200/2023-studio-1/blob/014ea56103446c9d44cc8e0e4715ef83f0eedeb8/assets/wiki/Minecraft.jpg)

**Star Dew Valley Inventory**

![star dew inventory](https://github.com/UQcsse3200/2023-studio-1/blob/014ea56103446c9d44cc8e0e4715ef83f0eedeb8/assets/wiki/Stardew.png)

# Prototype User Interface 
As seen below the current design for the inventory user interface implements individual inventory and toolbar components.  Building upon the inspirations discussed above in other similar games.  We have gone for a simple styling that blends in well with the overall style and feel of the faming simulation games overall design.  The inventory shows the players available item slots (up to 30 items), this is toogleable from the game screen.  The toolbar on the other hand will be always visible from the main game screen allowing the player to use their hotkeys to quickly switch between different items. The design seen below are intended for the polished final product a more basic implementation will be used for the first sprint. 

**Inventory UI Prototype v1** 

![inventory](https://github.com/UQcsse3200/2023-studio-1/assets/140460517/c94d9b79-60ae-41fd-b73c-e201fd955717)

**Toolbar UI Prototype v1**

![toolbar](https://github.com/UQcsse3200/2023-studio-1/blob/014ea56103446c9d44cc8e0e4715ef83f0eedeb8/assets/wiki/Toolbar.png)


# Sprint 1 Inventory Implementation 
Below you can see the current implementation of the User Interface for the player inventory allowing the user to see their toolbar as well as open their inventory.  This will be upgraded in future sprints to align with our teams prototype user interface designs.  However for the first sprint we focused on trying to provide the most functionality possible.

**Sprint 1 Toolbar User Interface**

![toolbar](https://github.com/UQcsse3200/2023-studio-1/blob/fb63d487835a54092ee1585dfb2c30f1fe2ba076/assets/wiki/current_inventory.png)

**Sprint 1 Inventory User Interface**

![inventory](https://github.com/UQcsse3200/2023-studio-1/blob/fb63d487835a54092ee1585dfb2c30f1fe2ba076/assets/wiki/current_inventory2.png)

Overall the inventory provided in sprint one has limited functionality in terms of being able to interact with and switch between items.  It wil be necessary to work on completing this functionality in terms of the inventory backend and front end throughout the next sprint in order to ensure that the inventory feature of our game is working to a good enough standard. We will need to have the following functionality completed:
- Pickup and display of items
- Item Rearranging 
- Item Selection 
- A comprehensive test suite 

# Sprint 2 Inventory Implementation
Within sprint two the user interface for the inventory was greatly improved allowing for the use to see and pickup items into their toolbar, rearrange the items as well as seeing the labels for the hotkeys and being able to see which item in the toolbar is currently selected.  The inventory colours and design still remains the same however this will be easily cleaned up in sprint 4 while we are polishing the game. However at this point the UI for the inventory and its functionality as a whole are complete. The new UI features can be seen below:

**Sprint 2 Toolbar User Interface**

![toolbar](https://github.com/UQcsse3200/2023-studio-1/blob/fb63d487835a54092ee1585dfb2c30f1fe2ba076/assets/wiki/current_inventory.png)

**Sprint 2 Inventory User Interface**

![inventory](https://github.com/UQcsse3200/2023-studio-1/blob/fb63d487835a54092ee1585dfb2c30f1fe2ba076/assets/wiki/current_inventory2.png)







