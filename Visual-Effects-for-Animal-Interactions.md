Improving your wiki page is essential for providing clear and comprehensive documentation for your feature. Let's work on enhancing the content, clarity, and organization of your documentation to make it more informative and easy to understand:

## Visual Effects for Animal Interactions

### Overview

This documentation outlines the visual effects added to animal interactions in our game. These enhancements are designed to improve the player's experience by making these interactions more engaging and visually appealing. While they do not impact gameplay mechanics, they contribute to the overall aesthetics of the game.

### Damage Effect

When entities sustain damage, they exhibit a visual effect where they phase in and out of transparency, creating a "blinking" effect. This effect is demonstrated below:

![Damage Effect Demo](https://github.com/UQcsse3200/2023-studio-1/assets/108382720/bc6c987e-1220-45b3-b4c0-8a7408a9fc1a)

### Status Indicators

#### Exclamation

When chasing chickens or interacting with friendly animals, an exclamation mark appears above the animal. This indicator helps players identify interactions with these animals.

![Exclamation Indicator](https://github.com/UQcsse3200/2023-studio-1/assets/108382720/60aac46f-e7a6-4025-a491-6032cae3d9ad)

#### Red Exclamation

To distinguish between friendly and hostile animals, a red exclamation mark appears when enemy animals attack or behave aggressively.

![Red Exclamation Indicator](https://github.com/UQcsse3200/2023-studio-1/assets/108382720/f47d97fc-5b6a-498d-8a98-ea1f4bc9cf7e)

#### Fed

When players feed animals, a "fed" indicator, typically a happy face, appears above the animal, indicating that it has been fed.

![Fed Indicator](https://github.com/UQcsse3200/2023-studio-1/assets/108382720/44de676c-d8c9-4799-bd8e-bab4237017de)

#### Heart

Tamed animals exhibit a "heart" indicator, showing that they have been successfully tamed and are friendly.

![Heart Indicator](https://github.com/UQcsse3200/2023-studio-1/assets/108382720/d5b6d9ee-fe89-496e-a91b-6f650e95404c)

#### Question

When animals are interested in food, a "question mark" appears above them, indicating their curiosity or hunger.

![Question Mark Indicator](https://github.com/UQcsse3200/2023-studio-1/assets/108382720/d99518d6-8b03-4387-90d8-9ad008427001)

### System Overview

The visual effects for animal interactions are implemented through a series of components and controllers. The UML diagram below provides an overview of the system architecture:

![Animal Visual Effects UML Diagram](https://github.com/UQcsse3200/2023-studio-1/assets/108382720/703d8c9b-2a6a-40b3-bb5e-2ff69af34355)

#### Components and Controllers

- **Animal Entity**: This is the entity representing the animal in the game.

- **AnimationEffectsComponent**: This component inherits from `AnimationRenderComponent` and offers additional functionality for drawing the sprite with specific offsets and scales.

- **AnimationRenderComponent**: This component handles the rendering of the sprite, and its appearance is influenced by the alpha value controlled by the `BlinkComponent`.

- **AnimalEffectsController**: This controller is responsible for initiating and managing animation effects for the animal entity.

- **BlinkComponent**: The `BlinkComponent` is in charge of changing and monitoring the color (alpha value) of the sprite, resulting in the blinking effect.

This documentation should provide a comprehensive understanding of the visual effects implemented for animal interactions in your game, making it easier for developers to integrate or extend these features into the game's codebase.