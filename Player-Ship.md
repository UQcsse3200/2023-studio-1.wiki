The Player Ship aims to bring together most of the systems implemented in our in a way that gives the player purpose. It will extend on already implemented tiles, items, rewards & entitites, and will work closely with the quest framework in hopes of creating a meaninful player experience. 

This page details the higher level design of how components will extend on existing functionality, how they will interact with each other, and how they will interact with the quest framework & storyline.

# `Ship` Entity
The `Ship` Entity will be a physical structure placed on the map. It will be able to be interacted with by the player, and will visually update to match it's current 'repair' state. Along with the already implemented `PhysicsComponent` and `ColliderComponent`, the `Ship` Entity will contain the following new components:

## `ShipProgressComponent`
This component will handle the `Ship`'s internal state of repair. It will listen for `addArtefact` events on the `Ship` entity, which will pass the number of `ShipArtefactItem`s the player is using on the ship, and increment its internal state of repair by that amount. It will also trigger a `progressUpdated` event on the `Ship` Entity along with the current state of repar for other components to use.

## `ShipTimeSkipComponent`
After a certain number of repairs is reached, the player will be able to 'sleep' through the night by interacting with the ship. This component will handle listening for the `progressUpdated` events triggered by the `ShipProgressComponent`, and will 'unlock' the sleeping functionality after the threshold has been reached. It will also listen for `timeSkip` events which will be triggered by the player interacting with the ship. Once the sleeping functionality is unlocked and a `timeSkip` event is triggered, this component will handle calling the time service to skip to the next morning. 

## `ShipAnimationController`
This component will function as a way of visually showing the `Ship`'s repair state. It will listen for `progressUpdated` events, and change the current animation depending on thresholds that are reached. For sprint 3, these will be simply showing more parts of a single sprite, but in the future this would control actual animations. 

## `ShipLightComponent` [sprint 3 bonus]
Similar to the sleeping functionality, once a certain number of repairs is reached the ship will be able to emit a light. 

## `ShipUIComponent` [sprint 3 bonus]
This component will help the player understand the ship functionality and minimise the need for multiple hotkeys for sleep, light & repair functionality.

# `ShipArtefactItem`

# `ShipDebris` Entity

# `ShipArtefactTile`

# `ShipArtefactClueItem`