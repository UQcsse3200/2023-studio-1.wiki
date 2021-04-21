# Overview
The Input System is used to process inputs from the user, e.g. mouse movements, keyboard presses, touch interactions, etc.

## Key System Components

1. **Input Factory** - Implements the 'Abstract Factory Pattern' to create type-specific input factories: `InputFactory`.
2. **Type-specific Input Factory** - Creates input handlers of the matching input type, for example: `KeyboardInputFactory`.
3. **Input Handler** - Processes given inputs, for example: `KeyboardPlayerInputComponent`, `KeyboardTerminalInputComponent`.
4. **Input Service** - Iterates through registered input handlers until the input is processed: `InputService`.

## Creating Input Handlers

TO DO: text

<img src="https://github.com/UQdeco2800/game-engine/blob/84a5d0c7f49d0ea98d0825cceb1a2b1b5a2a6e67/assets/wiki/InputSystemUML.jpg" width="300">

## Processing Input With the Input Service

The Input Service is set as the game's input processer which means it will receive all user input. All active input handlers must register themselves with the Input Service and provide a priority level. The Input Service maintains a list of the registered input handlers, sorted by ascending priority. When input is received, the input service iterates through the list of input handlers until the input is processed.

### Use Case
There are three input handlers 1, 2 and 3, with priority orders 1, 2 and 3, respectively. The input can be handled by input handlers 2 and 3. 

<img src="https://github.com/UQdeco2800/game-engine/blob/84a5d0c7f49d0ea98d0825cceb1a2b1b5a2a6e67/assets/wiki/InputSystemSequence.jpg" width="800">

The user has pressed down a key. The Input Service sends the input to the input handlers ascending priority order. 

Input handler 1 cannot process the input, so it is passed to input handler 2. The input is processed by input handler 2, and therefore is not passed on to input handler 3.


## Supported Input Types

Currently the Input System only supports mouse and keyboard input, but can be extended to support more input types. Starting code to support touch gestures using libgdx's `GestureDetector` interface is viewable in `InputService` and `InputComponent`.

This is an example of how you might extend the code architecture to support touch gestures:

<img src="https://github.com/UQdeco2800/game-engine/blob/84a5d0c7f49d0ea98d0825cceb1a2b1b5a2a6e67/assets/wiki/InputSystemUML_extended.jpg" width="600">

## Patterns Used

- Abstract factory pattern