[This page is still under construction]

Hostiles were added to make the game more dynamic, increase player engagement and develop more character in the game's storyline. They provide a layer of complexity to the gameplay by actively working against the player's goals. The introduction of hostiles also justifies the inclusion of weapons which adds an additional level of progression for the player. It was decided that the hostiles would all have a cute design as to preserve the warm, relaxed mood of the game. 

## Behaviours
Each hostile can hinder the player in a different way. 

### Attacking the player
Watch out! Hostiles can damage the player; keep a keen eye on your health.

### Consuming oxygen
Hostiles can reduce the oxygen level of the planet, undoing your plants' hard work.

### Destroying plants
Hostiles can destroy your plants, hindering your ability to maintain the farm. 

## Hostile Species
### Oxygen Eater
<img width="153" alt="image" src="https://github.com/UQcsse3200/2023-studio-1/assets/98884418/84a34327-2f80-4cb3-967f-b5a86cbaaf05">

Sourced from: https://brewpanda.itch.io/flying-slime

### Dragonfly
<img width="171" alt="image" src="https://github.com/UQcsse3200/2023-studio-1/assets/98884418/8acb25fc-c97d-4097-ab75-5d4260ab0990">

Sourced from: https://elthen.itch.io/2d-pixel-art-dragonfly-sprites

### Bat
<img width="130" alt="image" src="https://github.com/UQcsse3200/2023-studio-1/assets/98884418/7dca4c63-edf2-4408-964a-00a1f9798a83">

Sourced from: https://im-dagon.itch.io/bat-animations-pixel-art-2d-free 

## Animations
The hostile animations are handled in much the same way as they are for [animals](https://github.com/UQcsse3200/2023-studio-1/wiki/Animals/#Animations)

## Adding new Animal EntityTypes
Please read https://github.com/UQcsse3200/2023-studio-1/wiki/Save---Load-game

## Entity Indicator

A key aspect of the gameplay is the presence of hostile animals, which affect the player's performance and contradict the game's victory conditions. However, due to the large scale of the map, it is important to make the players aware of the presence of hostile animals. In particular, players should be made aware of the existence of these enemy entities. These enemies do not target the player, but aim to affect the players progress in the game.

An indicator will be shown on the edge of the screen to direct the player in the direction of the off-screen entity. This will alert the player of the entity and thus will allow them to take the necessary actions to stop the hostile entity.

### UI Asset
![hostile_indicator](https://github.com/UQcsse3200/2023-studio-1/assets/125954702/1da0894d-d21f-424c-a582-fab1fefe2b53)


### Implementation 

To detect if an entity is on the screen this function was implemented in `CameraComponent`. This checks if the entities centre position is within the view of the camera
```java
  public boolean entityOnScreen(Entity entity) {
    Vector2 position = entity.getCenterPosition();
    return camera.frustum.pointInFrustum(position.x, position.y, 0);
  }
```

In the `EntityIndicator` class, the indicator will only be visible if `EntityOnScreen()` returns false
```java
    public void update() {
        if (cameraComponent.entityOnScreen(entity)) {
            indicator.setVisible(false);
        } else {
            indicator.setVisible(true);
            updateIndicator();
        }
    }
```

If the entity is not on the screen, then the indicator will need to be updated to point in the position of the entity.
```java
public void updateIndicator() {
        Vector2 entityPosition = entity.getCenterPosition();
        Vector3 entityPos = new Vector3(entityPosition.x, entityPosition.y, 0);
        cameraComponent.getCamera().project(entityPos);

        indicatorPosX = MathUtils.clamp(entityPos.x - OFFSET, OFFSET, 
                     Gdx.graphics.getWidth() - indicator.getWidth() - OFFSET);

        indicatorPosY = MathUtils.clamp(entityPos.y - OFFSET, OFFSET, 
                     Gdx.graphics.getHeight() - indicator.getHeight() - OFFSET);

        indicator.setPosition(indicatorPosX, indicatorPosY);
    }
```

It will convert the entities centre position to a 3D position and then project that on the camera component. This transforms the world coordinates of the entity into screen coordinates based on the cameras view. Next it will calculate the X and Y coordinates of the indicator by clamping the position to the screen. Note that `OFFSET` is the offset of the indicator from the edge of screen so it is not touching the very edge of the screen.

This ensures that the position `entityPos.X - OFFSET` is within the specified range. If the position is less than `OFFSET` then it sets the indicator to `OFFSET`. If its greater than `Gdx.graphics.getWidth() - indicator.getWidth() - OFFSET` then it is set to `Gdx.graphics.getWidth() - indicator.getWidth() - OFFSET`. This makes sure that the indicator only moves along the edge of the screen,

### UML
![UML](https://github.com/UQcsse3200/2023-studio-1/assets/125954702/d823d77d-17ae-408b-a1f7-e45c7da1bfe1)

![OxygenEaterAttackPattern](https://github.com/UQcsse3200/2023-studio-1/assets/140485817/5f983520-116e-433c-a0ea-75de13ea6e4d)

![ProjectileComponent](https://github.com/UQcsse3200/2023-studio-1/assets/140485817/dc6e3e6f-256c-4b78-90b7-a52349062d2e)


