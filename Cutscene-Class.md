# Cutscene Class
The cutscene class is used to generate a cutscene with a image, dialogue and a continue button. This can be used at any point throughout the game although it is intended to be mainly used by the story system of the game.

The Cutscene class constructor takes two inputs.
### `dialogue`
Is of type String. It represents the dialogue to be used to populate the cutscene. The dialogue text has automatic wrapping so line breaks aren't needed in the dialogue String but can still be added if you want to enforce vertical spacing between certain parts of the dialogue. Since the dialogue is spawned in using a Typing Label, extra formatting and animations can be applied to the text by adding tokens to the dialogue String. Examples on how to do this can be found [here](https://github.com/rafaskb/typing-label/wiki/Examples#using-tokens).
### `cutsceneType`
Is of type CutsceneType which is a enum defined in the Cutscene class. It has two possible values, `ALIEN` and `RADIO`, and determines what image is displayed next to the cutscene dialogue text. When `ALIEN` is given, it will spawn the alien quest giver sprite and when `RADIO` is given it will spawn the radio sprite (CURRENTLY BOTH SPAWN THE ALIEN NPC QUESTGIVER SPRITE SINCE A RADIO SPRITE HAS NOT BEEN CREATED YET).

## Spawning a Cutscene
To instantiate a cutscene object, simply define a Cutscene variable like below.

`Cutscene cutscene = new Cutscene("I've had word from a settlement that needs help. They're still hoping there are Minutemen out there somewhere.", Cutscene.CutsceneType.ALIEN);`

To actually spawn the cutscene (get it to display), you need to call the spawnCutscene method on the Cutscene object as shown below.

`cutscene.spawnCutscene();`

Doing so will generate a cutscene like the below.

![image](https://github.com/UQcsse3200/2023-studio-1/blob/main/assets/wiki/Cutscene%20Alien%20Example.PNG)

## Cutscene UML Diagram
![image](https://github.com/UQcsse3200/2023-studio-1/blob/main/assets/wiki/Cutscene%20UML%20Diagram.drawio.png)