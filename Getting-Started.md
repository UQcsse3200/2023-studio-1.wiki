# Project Structure
* [assets](../tree/main/assets): Contains supporting assets that aren't directly loaded by the game. This can include wiki images, documentation, texture files, etc.
* [source](../tree/main/source): Contains the source code of the game following the [libGDX project layout](https://libgdx.com/dev/project-generation/#project-layout). 

# Running the Game
The game uses the [Gradle](https://gradle.org/) build tool. Open the **source** directory with IntelliJ or another IDE with Gradle support to automatically install dependencies. Alternatively, Gradle will install dependencies when you first run the game.

A pre-setup Intellij project is provided which contains tasks to run, test, and build the game. This can be selected from the drop-down in the top right of the editor.

Alternatively from a terminal inside the **source** directory, you can run:
* `./gradlew run` to run the game.
* `./gradlew test` to run the unit tests.
* `./gradlew build` to build a release version of the game.
* `./gradlew clean` to delete the generated output directory.

Dependending on your OS, you may need to substitute `./gradlew` with `gradlew.bat` or `gradle` (if globally installed).

# Game Introduction

The example game provided is called **Box Boy**. It is a simple game with a player that runs around a forest filled with ghosts. There is also a main menu and settings screen.

## Screens & Game Areas

<p align="center">
<img src="https://github.com/UQdeco2800/game-engine/blob/58489b78ca29faa72ad87ceaeedaca666d30cea0/assets/wiki/ScreenManagement.png" width="800">
</p>

When you run the game, you'll first come to the **Main Menu Screen**. The 'Settings' button will take you to the **Settings Screen**, and the 'Start' button will take you to the **Main Game Screen**. 

The game always displays one screen at a time and can move between them like a state machine.

Screens can be split into game areas. This makes it easy to create different levels or areas within a screen. An example in the game of this is in the **Main Game Screen**, which currently has a **Forest Game Area**. 

In the example game

The Screen is responsible for initiating important game services, drawing the background, rendering the entities and handling input. When using game areas, some of these responsibilities can be delegated to the game areas.

Learn more about screens and game areas in [Screens](https://github.com/UQdeco2800/game-engine/wiki/Game-Screens).

## Entities

<p align="center">
<img src="https://github.com/UQdeco2800/game-engine/blob/58489b78ca29faa72ad87ceaeedaca666d30cea0/assets/wiki/entities.png" width="500">
</p>

There are a number of entities within the game including the trees, player and ghosts.

Learn more about entities in [Entity Component System (ECS)](https://github.com/UQdeco2800/game-engine/wiki/Entity-Component-System-(ECS)).
