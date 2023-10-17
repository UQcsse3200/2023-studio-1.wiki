# Feature Testing
The Terrain Movement Modifiers for the player and non-player entities are tested in the `PhysicsMovementComponentTest` and `PlayerActionsTest` classes. The JUnit tests in these files validate the **calculateVelocityVector()** method used in both the `PhysicsMovementComponent` and `PlayerActions` classes when updating the entity's speed. The JUnit tests in the `PhysicsMovementComponentTest` class also test to ensure that the flying entities are not affected by the terrain movement modifiers.

The terrain movement modifiers can be further tested within the game by observing entities' movement speeds on different terrain types. If an entity is spawned on ICE terrain, the entity will have noticeably increased speed until it walks off the ICE onto SNOW where the terrain movement modifier is much lower. Conversely, this effect is not observable in flying entities such as bats and fireflies.

# User Testing
If user testing is conducted for the terrain movement modifiers, it is recommended to use simple testing methods such as think-aloud, interviews, and questionnaires to gauge users' opinions on the speed modifiers in the game. These methods should try to determine the following:

|Topic|Insight|Reasoning|
|----|----|----|
|Player Movement Speed| test| test|
|Non-Player Entities Movement Speeds| test| test|
|Ease of Learning of Movement Modifiers| test| test|
|Satisfaction with Movement Modifiers for Different Terrain Tiles| test| test|

