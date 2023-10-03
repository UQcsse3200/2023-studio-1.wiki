# Fireflies
## Overview
Fireflies don't do much for the game in terms of gameplay, however what they do add is atmosphere and a large part of relaxing farming games are relaxing features that do not add much by their self but contribute to overall uplifting and fun experience for the player. And fireflies should contribute a hefty amount of this during the night.
## Design
The fireflies have a 5 frame animation that showcases their movement and individual changes in light intensity.

![fireflies](https://github.com/UQcsse3200/2023-studio-1/assets/82008326/cd62cbfd-ef76-4e67-a93f-c27a799e5b61)

## Design decisions 
### Art
The initial design had a 16x32 sprite (was made by Team 1):

![fireflies](https://github.com/UQcsse3200/2023-studio-1/assets/82008326/b0491ccb-7e12-4f2b-a0cb-e40cc44e140e)

![fireflies](https://github.com/UQcsse3200/2023-studio-1/assets/82008326/7b5c72f1-1e87-40d5-977d-48bd6685e611)

This design wasn't seen as quite fluid enough to mimic fireflies, so another design was created with more movement and space between the individual fireflies, this design was made by Team 2:

![fireflies](https://github.com/UQcsse3200/2023-studio-1/assets/82008326/ca2348e7-4810-43bd-b540-d04ec5209fb8)

![fireflies](https://github.com/UQcsse3200/2023-studio-1/assets/82008326/cd62cbfd-ef76-4e67-a93f-c27a799e5b61)

### Light
The colour and size of the light was picked to output a warm and soft light but not enough to fully illuminate areas of the map. This was decided to be as they are not intended to be a light source, although they output light. They use a [AuraLightComponent](https://github.com/UQcsse3200/2023-studio-1/wiki/Lighting-system#auralightcomponent) as this provided the necessary function / feel with minimal setup. 
## Programming decisions
Originally Fireflies would "run away" (de-spawn) from the player however this was changed as it felt better looks wise to have them around til morning / day time. They also use minimal components and use the [ECS](https://github.com/UQcsse3200/2023-studio-1/wiki/Entity-Component-System-(ECS)) to remain consistent with other animals whilst not impacting the performance of the game allowing more fireflies to be spawned in.