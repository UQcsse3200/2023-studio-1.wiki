# Introduction

Entities can be configured using config files with pre-defined properties.

The FileLoader reads JSON files and attempts to turn them into a given class.

## Key Components

* **File Loader** - :`FileLoader`.
* **Entity Factory** - Factory for creating similar types of entities: e.g. `PlayerFactory`, `NPCFactory`.
* **Group Config Class** - Defines the config classes for groups of entities: e.g. `NPCConfigs`.
* **Config Class** - Defines a config class with default properties: e.g. `PlayerConfig`, `BaseEntityConfig`, `GhostKingConfig`, etc.
* **Config File** - JSON file with values for properties that are defined in the corresponding config class or group config class, e.g. `NPCs.json`, `player.json`.

# Usage

* Player example: Config class
* Ghost and ghost king example: Group config class
