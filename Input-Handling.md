# Introduction
The Input System is used to process inputs from the user, e.g. mouse movements, keyboard presses, touch interactions, etc.

## Key System Components

1. **Input Factory** - Implements the 'Abstract Factory Pattern' to create type-specific input factories: `InputFactory`.
2. **Type-specific Input Factory** - Creates input handlers of the matching input type, for example: `KeyboardInputFactory`, `TouchInputFactory`.
3. **Input Handler** - Components that can process given inputs, for example: `KeyboardPlayerInputComponent`, `TouchPlayerInputComponent`.
4. **Input Service** - Iterates through registered input handlers until the input is processed: `InputService`.

## Creating Input Handlers

The Input System uses the Abstract Factory pattern to create input handlers that can process the received input. For example, if the user is using a keyboard and mouse, then the active input handlers should be able to process keyboard and mouse input; or, if the user is using a game controller, then the active input handlers should be able to process game controller input. The Abstract Factory pattern is quite a complex pattern, but is necessary for ensuring our code remains modular each time a new input-type is added.

### Architecture 
<p align="center">
<img src="https://github.com/UQdeco2800/game-engine/blob/84a5d0c7f49d0ea98d0825cceb1a2b1b5a2a6e67/assets/wiki/InputSystemUML.jpg" width="300">
</p>

## Processing Input

The Input Service is set as the game's input processer which means it will receive all user input. All active input handlers must register themselves with the Input Service and provide a priority level. The Input Service maintains a list of the registered input handlers, sorted by descending priority. When input is received, the input service iterates through the list of input handlers until the input is processed.

### Example
There are three input handlers 1, 2 and 3, with priority orders 10, 5 and 1, respectively. The input can be handled by input handlers 2 and 3. 

<p align="center">
<img src="https://github.com/UQdeco2800/game-engine/blob/84a5d0c7f49d0ea98d0825cceb1a2b1b5a2a6e67/assets/wiki/InputSystemSequence.jpg" width="800">
</p>

The user has pressed down a key. The Input Service sends the input to the input handlers ascending priority order. 

Input handler 1 cannot process the input, so it is passed to input handler 2. The input is processed by input handler 2, and therefore is not passed on to input handler 3.

# Usage

The input type is set in `InputService`. This will determine the type of input factory created. The following is an example for keyboard and mouse input.
```
private static final InputFactory.InputType inputType = InputFactory.InputType.KEYBOARD;
```

Input handlers can be created using the Input Factory. The following is an example to create an input handler for the player:
```
InputComponent inputComponent = ServiceLocator.getInputService().getInputFactory().createForPlayer();
```

`InputComponent` has methods to handle each type of input event (e.g. keyDown, scrolled, etc.); by default these methods do not process the input. Therefore, input handlers should override all relevant input handling methods. 

Input handlers extends `InputComponent` which registers itself on creation. However, the input handler must set its priority in its constructor using `this.setPriority({priority_level})`. 

# Behind the Scenes

## Why the Abstract Factory pattern?

To understand why this pattern is necessary, let's consider some the most basic way we could write code for moving the player up and down with a keyboard:
```
if (keycode == Input.Keys.W) {
  player.moveUp();
} else if (keycode == Input.Keys.S) {
  player.moveDown();
} 
```
If we now want to support a game controller we would have to extend it like so:
```
if (inputType == KEYBOARD) {
  if (input == 'W') {
    player.moveUp();
  } else if (input == 'S') {
    player.moveDown();
  }
} else if (inputType == GAME_CONTROLLER) {
  if (input == 'Y') {
    player.moveUp();
  } else if (input == 'A') {
    player.moveDown();
  }
}
```
You can see how the code will grow very quickly as soon as we try to add more functionality or more input types.

The Abstract Factory pattern allows us ... TO DO


## Supported Input Types

Currently the Input System only supports mouse and keyboard input, but can be extended to support more input types. Starting code to support touch gestures using libgdx's `GestureDetector` interface is viewable in `InputService` and `InputComponent`.

This is an example of how you might extend the code architecture to support touch gestures:

<p align="center">
<img src="https://github.com/UQdeco2800/game-engine/blob/84a5d0c7f49d0ea98d0825cceb1a2b1b5a2a6e67/assets/wiki/InputSystemUML_extended.jpg" width="600">
</p>