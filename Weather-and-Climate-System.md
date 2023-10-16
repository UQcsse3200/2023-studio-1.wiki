# ClimateController
The `ClimateController` is a class that contains all of the climate information for the `GameArea`. It manages so called `WeatherEvent`s, which occur periodically, or as a result of completing certain in-game quests.

`ClimateController` instances will be properties of `GameArea`s rather than the `ServiceLocator`, as the climate should only affect entities of the given `GameArea`.

## Handling WeatherEvents
The `ClimateController` keeps track of a `List` of `WeatherEvent`s, representing `WeatherEvent`s that are either currently happening, or scheduled to happen within a finite amount of time.

Of the `WeatherEvent`s that are active at any given moment, only one will occur at a given time (this `WeatherEvent` is referenced by the private member variable `currentWeatherEvent`). The `currentWeatherEvent` will modify the game environment in some way, as determined by the type and severity of the event (see section on the `WeatherEvent` class below).

### Random Weather Events
Random `WeatherEvent`s by default have a chance to occur once every in-game day. Every in-game day the `addDailyEvent()` method is called, determining whether or not an event should be added. The stats and the type of the event are also randomly generated. There is a **93%** chance every in-game day that an event will be created. Given that an event is generated, it has a **40%** chance of being a `RainStormEvent`, a **30%** chance of being a `BlizzardEvent`, a **20%** chance of being a `SolarSurgeEvent`, and a **10%** chance of being a `AcidShowerEvent`. The stats of the event will also be randomly generated, as detailed below:

- `numHoursUntil` will be a random integer in the range `[1, 23]`
- `duration` will be a random integer in the range `[1, 8]`
- `priority` will be a random integer in the range `[0, 3]`
- `severity` will be a random float in the range `[0.0f, 1.2f)`

### Adding Weather Events
A `WeatherEvent` can be added by calling the `ClimateController`’s `addWeatherEvent()` method passing in an instance of `WeatherEvent`.

### Updating Weather Events

All tracked `WeatherEvents` will be updated every hour using their `updateTime()` method. Then, for each active `WeatherEvent`s, the `ClimateController` will determine which has the highest priority, and assign this `WeatherEvent` to be the `currentWeatherEvent` (in the case where 2 events have the same priority, the event added to the `ClimateController` first will be made the `currentWeatherEvent`). Note that all tracked `WeatherEvent`s will be updated every hour, regardless of which `WeatherEvent`s are active or occurring.

## Climate’s Effects
When a `WeatherEvent` is the `currentWeatherEvent`, its `startEffect()` method will be triggered. At the end of the hour (i.e., when `updateWeatherEvent()` is called again), its `stopEffect()` method will be triggered (if the `currentWeatherEvent` has not yet expired, and remains the `currentWeatherEvent` after all `WeatherEvent`s are updated, then `startEffect()` will be triggered **again**).

### Game Mechanic Effects
The `ClimateController` has an `EventHandler`, which can be accessed through the `getEvents()` method. This `EventHandler` will be used by certain `WeatherEvent`s to trigger miscellaneous in-game effects (see the section on `WeatherEvent`s for more information). Hence, other components and entities may provide event listeners to this `EventHandler` in order to trigger miscellaneous changes to their state based on certain `WeatherEvent`s.

For instance, `AcidShowerEvent`s will periodically damage plants in the world. This is achieved by having `PlantComponent` add a listener to the `"damagePlants"` event on the `ClimateController`’s `EventHandler`, which will be cause damage to itself.

### Lighting Effects
In addition to affecting the game mechanics, certain `WeatherEvent`s may trigger changes in global lighting. A global brightness multiplier can be set from each event's respective `startEffect()` and `stopEffect()` methods, but the `ClimateController` also provides a way for `WeatherEvent`s to add periodic dynamic lighting changes (e.g., to simulate lightning strikes or to simulate an aurora during a solar surge). 

This is achieved via triggering an event added to the `ClimateController`'s `EventHandler` by default, called `"lightingEffect"`. The event listener for this event is the method `setLightingEffect()`, which takes in a `float duration` and a `Function<Float, Color> colourGradient`. The `duration` represents the duration of the lighting effect in seconds. The `colourGradient` is a function that accepts a `float` in the range `[0.0f, 1.0f]`, and returns a `Color` representing the colour offset at that time.

While a lighting effect is active (i.e., the time elapsed since `setLightingEffect()` was called is less than `duration` seconds), the `ClimateController` will update the global ambient lighting by the specified `colourGradient`. The lighting effect is updated every frame the game is not paused, along with the `ClimateController`'s `EventHandler` (using the `EventHandler`'s `update()` method) in the `updateClimate()` method.

# WeatherEvent
A `WeatherEvent` is an abstract class representing any form of weather event. Implementations of this class include `AcidShowerEvent`, `BlizzardEvent`, `RainStormEvent`, and `SolarSurgeEvent`.

`WeatherEvent`s have the following properties, which are initialised when a `WeatherEvent` is created:

- `numHoursUntil` - The number of hours until the `WeatherEvent` becomes active
- `duration` - The duration of the `WeatherEvent` once it becomes active. Note that a `WeatherEvent`’s duration will decrease while it is active, even if it is not occurring





- `priority` - An integer representing the importance of the `WeatherEvent`. For instance, if there are 3 active `WeatherEvent`s, the `WeatherEvent` with the highest `priority` will occur. In the instance where at least 2 `WeatherEvent`s are active simultaneously, the `WeatherEvent` added to the `ClimateController` first will occur
- `severity` - A float representing how ‘severe’ the `WeatherEvent` is. That is, how extreme their temperature and humidity modifiers will be. For instance, if a rain event can have a temperature modifier between -4 and -10, and a humidity modifier between 0.05 and 0.2, a severity of 1 will result in -10 and 0.2, while a severity of 0 will result in -4 and 0.05

`WeatherEvent`s also have the following publicly accessible methods which can be invoked by the `ClimateController`:

- `updateTime()` - Will decrement the `numHoursUntil` property if the `WeatherEvent` is inactive, or decrement the `duration` property
- `isActive()` - Returns a boolean value representing whether the `WeatherEvent` is active (that is, if `numHoursUntil` is 0, but `duration` is not)
- `getTemperatureModifier()` - Returns a temperature to be added on top of the `ClimateController`’s temperature
- `getHumidityModifier()` - Returns a humidity amount to be added on top of the `ClimateController`’s humidity

There are also a number of getter methods to access the priority, the temperature and humidity modifiers, and the severity.

## Visuals

### Acid Shower

Using the [particle system](../Particle-Effects), a rain effect is added to the screen. 

### Solar Surge

TODO

Effects
- UI renderer will listen to `weatherUpdate` event, then when they get the effect from the `ClimateController` then pass to renderer. 

## Implementations
- Solar flare - will increase the temperature of the world drastically
- Raining - humidity increase - rain can also have a severity which will determine the relative humidity increase.


# UML Diagram
Below is a UML overview of the core classes in the system (ignoring specific implementations).

![weatherSystemUML](https://github.com/UQcsse3200/2023-studio-1/blob/main/assets/wiki/uml/weatherSystemUML.png)
