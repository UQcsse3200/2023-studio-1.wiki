# Fireflies
## Overview
Fireflies don't do much for the game in terms of gameplay, however what they do add is atmosphere and a large part of relaxing farming games are relaxing features that do not add much by their self but contribute to overall uplifting and fun experience for the player. And fireflies should contribute a hefty amount of this during the night.
## Design
ADD ART HERE AND TALK IF YA WANT TEAM 2
## Design decisions 
### Art
Done by team 2 CAN TALK IF YOU WANT TEAM 2
### Light
The colour and size of the light was picked to output a warm and soft light but not enough to fully illuminate areas of the map. This was decided to be as they are not intended to be a light source, although the output light. They use a AuraLightComponent (LINK HERE) as this provided the necessary function / feel with minimal setup. 
## Programming decisions
Originally Fireflies would "run away" (de-spawn) from the player however this was changed as it felt better looks wise to have them around til morning / day time. They also use minimal component and use the ECS (LINK HERE) to remain consistent with other animals whilst not impacting the performance of the game allowing more fireflies to be spawned in.