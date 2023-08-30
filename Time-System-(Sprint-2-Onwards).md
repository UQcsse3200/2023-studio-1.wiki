# Overview

The time system serves as an integral part of Gardens of the Galaxy, providing dynamic updates and information to other dependent classes. Since this is a farming game, the core goals revolve around time as you build and expand your farm over time while growing plants that take time to harvest. Hence, it is essential that an intuitive yet easy-to-understand implementation of the time system is required so that other classes can interact easily with the time system and that valuable information is provided to these dependent classes.

This implementation of the time system provides working in-game time, where each day in the game lasts 12 minutes in real time. A visual implementation of the in-game time is also present at the top left of the screen, which has an indicator (sun or moon) as well as the current hour of the day (in 12-hour time). The time will dynamically update on the UI, and the indicator will update to match that time as well. For example, as the day turns into night, the sun will slowly set and the moon will eventually rise. This ensures that the player will always be informed of the current time through text and images, providing a much more visually appealing experience for the player. 

## Functionality

The aim of this revamped time version is to give entities the ability to perform actions based on the in-game time. Additionally, coupling should be reduced between our in-game time system and the time tools provided in the base game engine. To reduce unnecessary processing, entities behaviours that are time-based (eg: plant growing) should only be triggered on time events (eg: time advances by one hour). This way entities are not required to know anything about the time other than it just advances. 

## Implementation

In the base game-engine a `GameTime` class is provided. This is a service that controls the game time and can calculate various time metrics (eg: time since last frame was drawn, time since game started). To control the in-game time the `TimeService` class was created which controls and keeps track of the in-game time. Since the `GameTime` class was provided in the base engine, the descision was made to create another class that uses `GameTime` rather than adding functionality to the `GameTime` class.

The `TimeService` class has various methods to track time and notify entities of time changes. To track the time the `update()` method is called during the main game loop. Depending on whether the game is paused or not, it will calculate the time passed since the last frame and will add to the in-game time.

```Java
public void update() {
    // time is in ms
    long timePassed = ServiceLocator.getTimeSource().getTimeSince(lastGameTime);
    lastGameTime = ServiceLocator.getTimeSource().getTime();
    if (paused) {
        return;
    }
    timeBuffer += timePassed;
    // If time elapsed isn't one hour in the game, do nothing
    if (timeuffer < MS_IN_HOUR) {
        return;
    }
    hour += 1;
    timeBuffer -= MS_IN_HOUR;

    // If hour is between 0 and 23, day hasn't elapsed, do nothing
    if (hour < 24) {
        triggerHourUpdate();
        return;
    }
    hour -= 24;
    triggerHourUpdate();
    day += 1;
    triggerDayUpdate();
}

```

In this `update()` method, it will determine whether an hour/day has passed, and if so will notify registered entities that this has occurred. See more in the [usage](#Usage) section.

## Usage

### Pausing in-game time

In order to pause/resume the in-game time, the `setPaused(boolean state)` method should be used. Depending on the value of the `state` variable, the game will be paused/resumed which will affect the logic in the `update()` method.

```Java
public void setPaused(boolean state) {
    paused = state;
}
```

### Registering for hourly updates

With this time system, you can register entities so that their actions are triggered after each in-game hour passes. To register for an hourly update, you must use both the `addListener()` method which is provided in the base game-engine and the `registerHourUpdate()` method which is provided in the `TimeService` class. The process to add an event handler for the hourly updates is as follows:

1. Register the event handler with the entity system with `entity.getEvents().addListener("hourUpdate", this::methodName)`.
2. Add the entity to the list of registered entities in the time service with `ServiceLocator.getTimeService().registerHourUpdate(entity)`.

As an example, to register the entity called `entity` to run the `updateDisplay()` method every in-game hour is as follows:

```Java
public void create() {
    super.create();
    entity.getEvents().addListener("hourUpdate", this::updateDisplay);
    ServiceLocator.getTimeService().registerHourUpdate(entity);
    updateDisplay();
}
```
*Note: Ideally, this code block is placed in the `create()` method for the component, as it is run when the entity is created*


### Registering for daily updates

This process is very similar to regsistering an entity for hourly updates. The changes to use daily updates is as follows:

* Change the `hourUpdate` event name to `dayUpdate`
* Change the `registerHourUpdate()` method to `registerDayUpdate()`
