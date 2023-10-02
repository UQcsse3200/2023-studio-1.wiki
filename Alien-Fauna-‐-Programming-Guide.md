# Introduction 

This wiki page will be a handbook on how animals/entities can be created into the game. 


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

## Creation of Entity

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

## Adding interactions with animals and other non-tile entities
Please read https://github.com/UQcsse3200/2023-studio-1/wiki/Interaction-with-non%E2%80%90tile-entities



 