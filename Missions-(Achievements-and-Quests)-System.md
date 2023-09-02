# MissionManagerService
The `MissionManagerService` is a class that manages and tracks all in-game `Mission` progress. It stores a list of *all* `Achievement`s and a list of *active* `Quest`s (*Note: Completed quests are deleted once their reward is collected*).

The `MissionManagerService` provides the following publicly accessible methods that all classes can use to interact with the system:
- `MissionManagerService()` (constructor) - calls `register()` on all achievements in the array. Also sets up listening for hourly events with the `TimeService` and adds the `hourUpdate()` method as the event handler for this event.
- `addQuest()` - adds a `Quest` to the list of active `Quest`s, calls its `register()` method
- `hourUpdate()` - loops through all active `Quests` and calls their `updateExpiry()` method. If a `Quest` is mandatory, and has expired as a result of this update, a game over will be triggered

For sprint 2, mandatory quests may not be implemented, as a method of handling *game over* has not been created.
## MissionManagerService() - constructor
* Register for hourly events with the Time Service
*Would add `updateQuests()` as the event handler for the hourly update event

## UpdateQuests()
*Iterates through the array of quests stored in the mission service and calls the updateExpiry() method with an `amount` parameter of 1.

# The Mission class
The `Mission` class is an abstract class, which can be extended to specify an in-game mission (including an `Achievement` or `Quest`). It stores all information related to the mission and contains methods to allow the `MissionManagerService` to determine whether the player has completed the mission.

The following methods have a default implementation:
- `getName()` - returns the name of the Mission

Below are descriptions of a variety of methods that should be overridden by anyone who would like to create their own in-game Missions.
## register()
The `register()` method is called when the Mission is registered to the `MissionManagerService`. In this method, you should add all of the event listeners to the `MissionManagerService` which your Mission will listen to (see Event listeners section for more details), using an enum from the `MissionEvent` enum class.

Say, for instance, you would like your Mission to listen to the “plant” event (triggered when a plant is planted, and given a reference to the type of plant planted), then you would add the following line to your `Mission`’s `register()` method:

```java
ServiceLocator.getMissionManager().getEvents().addListener(MissionEvent.PLANT);
```
### Event listeners
When a `Mission` is registered to the `MissionManagerService`, it should begin listening to events on the `MissionManagerService`’s `EventHandler`. The idea is that certain interactions and occurrences in-game may cause events to be triggered. Internally, the Mission should have methods that update the state of the tracked stats when certain key events are triggered (e.g., the planting of a corn crop causes a mission to increment an `int numCornCropsPlanted` property through some private method).
## isCompleted()
Returns a boolean value, representing whether a mission has been completed by the player. This should be overridden by any `Mission` class to specify the criteria that cause a mission to be completed.
## getDescription()
Returns a string description of the `Mission`. This should be overridden by any `Mission` class. If you would like the Mission to display information about the player’s progression through the Mission, this should be included in the text description returned by this method.
### Future Ideas?
Maybe add markdown or html tags for bold and italics text or something.
## Example
Name: “Corn Cadet” “Corn Colonel” “Corn Captain” “Corn Connoisseur”
Description: “
Plant 50 corn. Become a corn cadet.
Progress: 25 out of 50 corn crops planted.
”
## Implementations
### Achievements
`Achievement`s are abstract missions that are tracked statically throughout the course of the game. Once a player completes an achievement, it is completed permanently.
### Quests
`Quest`s are abstract missions with the addition of a `Reward` class instance property representing the reward that one gets from completing the `Quest` **(v1 only!)** or an array of `Milestone`s which represent the `Milestones` to completing the `Quest`. `Quest`s, also have a time limit, and store an `int` duration representing the number of hours the `Quest` is active before it expires.

It provides the following method implementations by default:
- `isExpired()` - returns a `boolean` value, representing whether this `Quest` has expired
- `isMandatory()` - returns a `boolean` value, representing whether this `Quest` is mandatory. Mandatory `Quest`s will result in a game over if not completed before the expiry
- `collectReward[s]()` - **v1**: calls `collect()` on this `Quest`’s reward instance if uncollected, **v2**: calls `collectReward()` on all completed milestones in this `Quest` (if that milestone’s reward has not been collected)
- `updateExpiry(int amount)` - decrements the expiry time by `amount` hours

In the current version of the `Mission`s system, there are 2 versions of the `Quest` class implementation, which should be decided upon by the studio:
- **v1** - all `Quest`s are either complete or incomplete. When a `Quest` is completed, the associated reward can be collected, and the `Quest` is removed from the list of active `Quest`s in the `MissionManagerService`
- **v2** - all `Quest`’s have an array of `Milestone` class instances. Milestones are achieved progressively (once one milestone is achieved, the next milestone is tracked). When a milestone is completed, its associated reward can be collected via the `collectRewards()` method.
# MissionEvent enum
The `MissionEvent` enum is an enum class that stores all events handled by the `MissionManagerService`’s `EventHandler`. Each enum corresponds to a string representation of the event. This decision was made to reduce the chance that an event listener or trigger is mis-typed, and allows the precise string representation of these events to change easily.
# The Milestone class **(v2 only!)**
The `Milestone` class is an abstract class, which can be extended to specify a milestone for an in-game `Mission`. An example of two milestones in this Mission system would be *plant 5 corn plants* and *plant 20 corn plants*. It would have a basic Mission name (e.g., *corn cadet*), the value required to reach (eg: 50), and the reward class for achieving that milestone. It would also store whether it was achieved or not.
## getName()
Returns the name of the `Milestone`. For example, “Corn Cadet”, “Corn Colonel” or “Corn Captain”.
## isAchieved()
Returns whether the `Milestone` has been achieved.
## getValue()
Returns the value the player is required to reach in order to achieve the `Milestone`. For example, if the `Milestone` would require the player to plant 5 corn crops `getValue()` would return 5.
## collectReward()
Returns the reward class for the given `Milestone`
# Reward class
The `Reward` class is an abstract class representing an in-game reward that can be collected as a result of completing a mission **(v1 only!)** or milestone **(v2 only!)**. The public `isCollected()` method is provided by default, and returns `true` iff the reward’s `collect()` method has been called.
## collect()
This method executes the logic associated with collecting this `Reward`. This may include adding some items to the player’s inventory, permanently boosting a player’s stat, or enabling some in-game progression.
## Implementations
### ItemReward
An `ItemReward` is constructed with a list of `Item`s. On `collect()`, an `ItemReward` will add the list of items to the player’s inventory.
### StatReward
A `StatReward` is a reward which, on `collect()`, will permanently or temporarily increase one of the player’s stats.
### MultiReward
A `MultiReward` is constructed with a list of rewards (e.g., 2 `ItemReward`s and a `StatReward`). On `collect()`, a `MultiReward` will collect all of the rewards in its list.