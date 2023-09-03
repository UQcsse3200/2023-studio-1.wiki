## Description
The functionality of the oxygen level of the planet on which the game takes place. 

The planet's atmospheric oxygen percentage is to be displayed in a similar fashion to the GameTimeDisplay, with a small, constant display present.
The functionality of the oxygen system includes the following:

Oxygen can be added/produced and removed/consumed from the planet. This can be performable by any entity, such as mobs, tractors or potentially other 'combustion related' future items like campfires.
The addition/removal of oxygen is available through two configurations: singular and continuous, with continuous being an hourly addition/consumption rate. (The idea is for entities like animals or a running tractor using up a constant rate of oxygen.)


An OxygenLevel interface to be implemented by this singleton class as well as any other future oxygen-storing items, a potential example being a player's personal tank in their spacesuit.

## Implements:
### OxygenLevel interface
An interface of the primary methods for an oxygen-holding object, initially just the planet.
### PlanetOxygenController
A singleton 'subject' class used to log and report on oxygen production and consumption on the planet.
### OxygenLevelDisplay?

