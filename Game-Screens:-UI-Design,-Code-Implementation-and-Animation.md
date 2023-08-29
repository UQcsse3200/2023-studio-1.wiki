# Game Screens: UI Design, Code Implementation and Animation Wiki

This is where the design iterations, mock-ups, code implementation and other relevant information for the game's several menu screens will be located. 

## Design iterations 

During the ideation process, our team reached a consensus that the main menu should showcase a celestial garden, with the user's perspective gazing out into the cosmic expanse. Once this concept took root, we drew inspiration from a series of space-themed images to craft our initial sketches and bring our final product to life. The very first iteration of the UI for the home screen system was design. These mocks were made so that the team had a rough idea of the final design, and we knew what we were working towards. 

<img width="668" alt="Screenshot 2023-08-23 at 9 24 58 am" src="https://github.com/UQcsse3200/2023-studio-1/assets/140562296/b253d0eb-0663-4e86-a5eb-1b108a3d6d56">
<img width="666" alt="Screenshot 2023-08-23 at 9 24 50 am" src="https://github.com/UQcsse3200/2023-studio-1/assets/140562296/30a75a12-88df-4d07-b38b-2e708877541b">

During the user testing and feedback process, the design committee expressed concerns about the blend of realistic and pixelated images and strongly advocated for a uniform pixelated aesthetic throughout the game. This input led us to explore the idea of incorporating pixelated asset images, including plants and characters, which were originally intended for in-game use. Thus, the second iteration of the background skin was developed: 

![galaxy_home_still](https://github.com/UQcsse3200/2023-studio-1/assets/140562296/b10d777e-390a-4778-bc44-00be7fc25b89)

The new designs received a positive response from both the design committee and our own team. It was rewarding to see that the pixelated aesthetic resonated so well with everyone.

##  Main Screens Code Implementation 

In the development of our game, we have implemented a main menu using the MainMenuDisplay class. One of the key elements of this main menu is the background image. In this wiki, we will delve into the role and implementation of this background image. The background image in the main menu plays a crucial role in setting the tone and atmosphere of our game. It serves as the first visual impression for players and can significantly impact their initial perception of the game world. In our case, the background image represents the backdrop for our main menu, and it aligns with the theme and narrative of our game, creating a visually appealing and immersive experience. The approach of incorporating the background image through LibGDX provides flexibility for future enhancements. This level of customization allows us to adapt the main menu's visual style as needed. The background image in the MainMenuDisplay class is a vital component that enhances the overall aesthetic appeal of our main menu. Its implementation, utilising the capabilities of LibGDX, enables us to create an engaging and immersive introduction to our game, "Gardens of the Galaxy."

The background image is added to the MainMenuDisplay class through the use of the LibGDX framework. Here's how it is implemented:

`Image title =
    new Image(
        ServiceLocator.getResourceService()
            .getAsset("images/galaxy_home_still.png", Texture.class));
`

In the code snippet above, we create an Image object named title. We use ServiceLocator.getResourceService() to access game resources, and .getAsset() loads the background image from the specified path ("images/galaxy_home_still.png"). The image's dimensions are set to match the width and height of the game window, ensuring it covers the entire screen.

`title.setWidth(Gdx.graphics.getWidth());
title.setHeight(Gdx.graphics.getHeight());
title.setPosition(0, 0);
`

These lines set the dimensions of the title image to match the width and height of the game window, making it fullscreen.
The setPosition(0, 0) call ensures that the image is positioned at the centre of the screen.

`table.add(title);
`

Finally, the title image is added to the table layout, which is part of the main menu's UI layout.

## Transition Screen

## Buttons Interaction

## Animation Design Iterations

Our approach to designing animations was grounded in a philosophy of maintaining a balance between engagement and user-friendliness. The background skins for our main menu, controls, and settings screens were already carefully crafted to be high-contrast and visually appealing. Therefore, we aimed to complement these designs with animations that were subtle yet captivating. For our animations, we decided to incorporate two prominent elements from our game world: a character and a plant. These elements are not only recognizable to players but also provide a connection to the in-game environment. Animating these elements allowed us to infuse life and personality into our user interface. The animations involved simple vertical motion—moving the character and plant up and down at the top of the screen. This motion was synchronized with the title of our game, creating a harmonious visual rhythm. The goal was to make the animations a seamless part of the user interface, evoking a sense of continuity and immersion. User testing and feedback were integral to the animation design process. We conducted usability tests with a diverse group of players to gather insights into their reactions and preferences. The feedback received was overwhelmingly positive, with players expressing appreciation for the subtle animations that added depth to our main menu and screens.


![menu_animations0](https://github.com/UQcsse3200/2023-studio-1/assets/140562296/b96d491a-12df-404d-a59d-a06200ab9534)

