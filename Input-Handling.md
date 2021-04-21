# Overview
The Input System is used to process inputs from the user, e.g. mouse movements, keyboard presses, touch interactions, etc.

## Key System Components

1. Input Factory - Implements the 'Abstract Factory Pattern' to create type-specific input factories.
2. Type-specific Input Factory - Creates input handlers of the matching input type.
3. Input Handler - Processes given inputs.
4. Input Service - Iterates through registered input handlers until the input is processed.

*Dependency diagram*

## Example scenarios

### Example 1: Handling input

There are three input handlers 1, 2 and 3, with priority orders 1, 2 and 3, respectively. The input can be handled by input handlers 2 and 3. 

*insert:* InputSystemSequence.jpg 

The user has pressed down a key. The Input Service asks the input handlers to process the input in ascending priority order. Input handler 1 cannot handle the input, therefore it is passed to input handler 2. The input is handled by input handler 2, and therefore is not passed on to input handler 3.


## Supported Input Types

Currently the Input System only supports mouse and keyboard input, but can be extended to support more input types. Starting code to support touch gestures using libgdx's `GestureDetector` interface is viewable in `InputService` and `InputComponent`.


## Patterns Used

- Abstract factory pattern