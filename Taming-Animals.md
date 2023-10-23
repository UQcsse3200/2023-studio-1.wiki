### Begin Taming
To begin to tame a passive animal, an event listener that would listen out for the "feed event was added to the game. When this event has been triggered, it will enter the main logic for taming. More information about the addition of events and events listener can be found at [Event Systems](https://github.com/UQcsse3200/2023-studio-1/wiki/Event-System)

```java 
  @Override
  public void create() {
    entity.getEvents().addListener("feed", this::feedAnimal);
  }

```

### Taming Logic
The main logic for taming is that it uses pseudo random number generator to determine if the animal is tamed or not. Each animal species will have different tame levels, making it easier/harder to tame a specific animal. Down below is just a code segment of the tame logic. To feed the animal, the player **must** be holding the Animal's favourite food. This info is found in [Alien Fauna Passive](https://github.com/UQcsse3200/2023-studio-1/wiki/Alien-Fauna-%E2%80%90-Passive)

When the animal is fed, a random decimal is generated. If this decimal is higher than the taming probability, the animal would them be tamed. If not, a **numTimesFed** counter is incremented. If this counter exceeds a threshold, the animal would then automatically be tamed. This was done so that the player would not get frustrated when trying to tame the animals. 

```java 
// Generate RNG number for taming
double randomDecimal = generateRandomDecimal();
if (numTimesFed == tamingThreshold || randomDecimal > tamingProbability) {
        isTamed = true;
        ServiceLocator.getMissionManager().getEvents().trigger(MissionManager.MissionEvent.ANIMAL_TAMED.name());
   } else {
           numTimesFed++;
          } 
```

### Tamable Component UML Diagram 
<img width="650" src="https://github.com/UQcsse3200/2023-studio-1/assets/98884418/1085ae79-8f5b-471a-b89d-c6587169bb95">

### System Overview
The taming feature in the game is handled by the following classes.
![image](https://github.com/UQcsse3200/2023-studio-1/assets/108382720/7a034345-d552-4f46-8a09-1daa880c74a7)

### Sequence Diagram
<img width="808" alt="Screen Shot 2023-10-23 at 12 58 50 pm" src="https://github.com/UQcsse3200/2023-studio-1/assets/138341937/5fe486c7-0d54-4359-9e69-e1564028eb20">


