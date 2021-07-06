# Project Structure
* [assets](../tree/main/assets): Contains supporting assets that aren't directly loaded by the game. This can include wiki images, documentation, texture files, etc.
* [source](../tree/main/source): Contains the source code of the game following the [libGDX project layout](https://libgdx.com/dev/project-generation/#project-layout). 

# Running the Game
The game uses the [Gradle](https://gradle.org/) build tool. Open the **source** directory with IntelliJ or another IDE with Gradle support to automatically install dependencies. Alternatively, Gradle will install dependencies when you first run the game.

## From IntelliJ
A pre-setup Intellij project is provided which contains tasks to run and test the game.
1. Create a new directory **.idea** under **source/**, so that the path of this folder is **game-engine/source/.idea/**

2. Copy the contents of **.idea.template** into **.idea**. You should now have the path **game-engine/source/.idea/workspace.xml**

3. Open the **source** directory in IntelliJ as an existing project. Say yes to importing Gradle settings.

4. Under project settings (File > Project Structure > Project), select version 11 as the project SDK and language level.
<img src="https://github.com/UQdeco2800/game-engine/blob/main/assets/wiki/intellij_version.png" width="800"/>

5. Run or edit the game using the provided build tasks.
<img src="https://github.com/UQdeco2800/game-engine/blob/main/assets/wiki/intellij_run.png" width="500"/>

## From command-line
Alternatively from a terminal inside the **source** directory, you can run:
* `./gradlew run` to run the game.
* `./gradlew test` to run the unit tests.
* `./gradlew build` to build a release version of the game.
* `./gradlew clean` to delete the generated output directory.

Dependending on your OS, you may need to substitute `./gradlew` with `gradlew.bat` or `gradle` (if globally installed).

## On MacOS
Depending on your version of MacOS, you may encounter an issue with the game launching but no screen appearing. Make sure you check the [MacOS Setup Guide](https://github.com/UQdeco2800/game-engine/wiki/MacOS-Setup-Guide) to troubleshoot this issue and get the game running.

# Game Introduction

The example game provided is called **Box Boy**. It is a simple game with a player that runs around a forest filled with ghosts.
The following sections will give a light overview on how the game is put together.

## Screens and Game Areas

The game is composed of a number of screens and can only display one screen at a time. Within Box Boy there are 3 screens:
- Main Menu Screen: [`/screens/MainGameScreen.java`](https://github.com/UQdeco2800/game-engine/blob/58489b78ca29faa72ad87ceaeedaca666d30cea0/source/core/src/main/com/deco2800/game/screens/MainGameScreen.java)
- Main Game Screen: [`/screens/MainMenuScreen.java`](https://github.com/UQdeco2800/game-engine/blob/58489b78ca29faa72ad87ceaeedaca666d30cea0/source/core/src/main/com/deco2800/game/screens/MainMenuScreen.java)
- Settings Screen: [`/screens/SettingsScreen.java`](https://github.com/UQdeco2800/game-engine/blob/58489b78ca29faa72ad87ceaeedaca666d30cea0/source/core/src/main/com/deco2800/game/screens/SettingsScreen.java)

The screens are managed by GDX Game: [`/GdxGame.java`](https://github.com/UQdeco2800/game-engine/blob/58489b78ca29faa72ad87ceaeedaca666d30cea0/source/core/src/main/com/deco2800/game/GdxGame.java), which makes it easy to move between them like a state machine.

When you run the game, you'll first come to the **Main Menu Screen**. From here you'll see the main menu, where the 'Settings' button will take you to the **Settings Screen**, and the 'Start' button will take you to the **Main Game Screen**. 

Screens can also contain game areas which makes it easy to create different levels or areas within a screen. An example in the game of this is in the **Main Game Screen**, which currently has a **Forest Game Area**. The Forest Game Area is a good place to get started within the code:  [`/areas/ForestGameArea.java`](https://github.com/UQdeco2800/game-engine/blob/58489b78ca29faa72ad87ceaeedaca666d30cea0/source/core/src/main/com/deco2800/game/areas/ForestGameArea.java).

<p align="center">
<img src="https://github.com/UQdeco2800/game-engine/blob/98dbafe8e19a2b359bc70694a5fe08bf22ec73e0/assets/wiki/ScreenManagement.png" width="600">
</p>

Screen are responsible for initiating important game services, drawing the background and UI, rendering the entities and handling input. When using game areas, some of the screen's responsibilities can be delegated to the game areas. 

In the game, the Main Game Screen intialises important services such as the Physics Service, Input Service, Entity Service, etc., as well as loads assets and creates the UI for the screen. The Forest Game Area is then responsible for loading game area-specific assets, drawing the background tiles, drawing game area-specific UI, creating the trees, player and ghosts, and playing the background music.

Learn more about screens and game areas in [Game Screens](https://github.com/UQdeco2800/game-engine/wiki/Game-Screens).

## Entities

<p align="center">
<img src="https://github.com/UQdeco2800/game-engine/blob/58489b78ca29faa72ad87ceaeedaca666d30cea0/assets/wiki/entities.png" width="400">
</p>

There are a number of entities within the game including the trees, player and ghosts.

Learn more about entities in [Entity Component System (ECS)](https://github.com/UQdeco2800/game-engine/wiki/Entity-Component-System-(ECS)).
