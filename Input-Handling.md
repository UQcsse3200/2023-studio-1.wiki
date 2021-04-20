# Overview
The input handling system is used to process inputs from the user, e.g. mouse movements, keyboard presses, touch interactions, etc.


## Key System Components
1. Input Factory - Creates the 'Type-specific Input Factory'
2. Type-specific Input Factory - Creates input handlers of the matching input type
3. Input Handler - Does something interesting for given inputs
4. Input Service - Iterates through registered input handlers until the input can be handled

*Diagram here*

## Patterns Used
- Abstract factory pattern