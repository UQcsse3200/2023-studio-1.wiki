# Lore
## Player
15 years ago, humanity fled earth due to a world-ending calamity. Ever since, the remainder of the survivors have been aboard a ship bound for Alpha Centauri. Upon arrival, a ship called the Mothership has been searching the solar system for habitable planets. The player was a scout, looking at the habitability of one particular planet. However, an unforeseen massive solar flare fried the ship’s electronics as the player character was entering the upper atmosphere, causing them to crash down onto the surface of the planet.

The story is split into 3 acts:
- Act I (Max 3 Days) - The player is trying to gain Jarrael’s trust after crash landing and destroying their work
- Act II (Max 6 Days) - The player is attempting to make contact with the rest of humanity after gaining Jarrael’s trust
- Act III (8 to 9 Days) - The player is attempting to increase the oxygen content of the atmosphere enough to allow humanity to live on the planet

Note the duration of each act was revised between Sprint 3 and Sprint 4. Originally, Act I was 5 days, Act II was 10 days, Act III was 15 days. The studio agreed this was too long, given the content that the game had to offer, and so these acts were shortened for sprint 4.

## Alien NPC (called Jarrael until further discussions with Studio)
The Alien NPC (a.k.a., Jarrael), was an engineer of the Karreshiq people, who was send to the site where the player crash landed to cultivate crops and repair the atmosphere of the planet.

Jarrael is initially hostile towards the player, as the crash landing caused much of Jarrael’s work to be destroyed. However, after the player gains their trust and tells Jarrael of the situation, Jarrael feels sympathy towards the player’s plight, having experienced something similar with their own people. This leads Jarrael to help the player repair the ship’s radio device to let them regain contact with the Mothership, and eventually to help the player increase the oxygen content of the atmosphere to make it liveable for humanity.

### Alien NPC’s Civilisation (called Karreshiq until further discussions with Studio)
The Karreshiq were an advanced species of humanoid creatures which hopped between solar systems every few millenia. Long ago, they made contact with the human race on Earth, but were driven out after some unspecified disagreements. They made their new homes on a planet in Alpha Centauri, where the player eventually crash lands. However, an event known to the Karreshiq as The Night of the Black Sun wiped out a majority of their people, and greatly damaged the atmosphere of their planet.

# Implementation Details
The storyline of the game will be told in 3 Acts, which are represented mechanically through in-game mandatory `Quest` class instances.

These mandatory quests (a.k.a., main quests) are completed by completing other *story quests*. Story quests are non-mandatory quests which do not expire. Story quests are automatically accepted after completing another quest (e.g., in Act I, the quest to harvest crops is automatically made active after the player completes the quest to plant crops). Main quests are automatically accepted after an AutoQuest (a special type of quest whose reward is automatically collected when the player accepts the quest) completes, signalling the beginning of the next Act.

As rewards for completing story quests and main quests, the player is presented with one of a variety of screens. These screens are summarised in the next section.

Note - If studio members would like to add their own `Quest`s to the game, we recommend they add their quests as a reward to one of the story quests (so that they are added to the game when a story quest is completed). We recommend they add them such that the added quest becomes selectable from the Alien NPC’s selectable quests UI (all story quests are automatically accepted when the `QuestReward` for each story quest is collected). This can be done by appending the `Quest` to the `questsToAdd` variable in one of the story quests. Act II and Act III are the best places to add non-story/custom quests.

## Screens
These screens will display sprites and possibly small animations, along with text and a skip button. The text displayed on these screens will be used to convey storyline information to the player.

### Introduction Screen
This screen introduces the game, and has an image of the planet coming into frame on a space background. It displays the following text:

> 15 years ago, humanity fled earth due to a world-ending calamity.
> 
> The MOTHERSHIP was the largest vessel of human life which fled Earth, leading the last survivors of your people to ALPHA CENTAURI.
> 
> 
> Upon arrival, the MOTHERSHIP had been sending explorers to search the solar system for habitable planets.
> 
> You were meant to be one such individual.
> 
> 
> As you descend into the upper atmosphere, a powerful SOLAR SURGE fries your ship’s electronics.
> 
> You plummet onto the planet’s surface…

#### Intro Text
```
{SLOWER}{WAIT=0.5}15 years ago, humanity fled earth due to a world-ending calamity.

{WAIT}The {COLOR=#3ABE88}MOTHERSHIP{COLOR=WHITE} was the largest vessel of human life which fled Earth, leading the last survivors of your people to {COLOR=#3ABE88}ALPHA CENTAURI{COLOR=WHITE}.


{WAIT}Upon arrival, the {COLOR=#3ABE88}MOTHERSHIP{COLOR=WHITE} had been sending explorers to search the solar system for habitable planets.

{WAIT}You were meant to be one such individual.


{WAIT=1}As you descend into the upper atmosphere, a powerful {COLOR=#3ABE88}SOLAR SURGE{COLOR=WHITE} fries your ship’s electronics.

{WAIT=1}You plummet onto the planet’s surface…
```
### Alien NPC Dialogue Screen
This screen will just have a picture of the alien npc along with the dialogue necessary. This screen helps to progress the story of the game by giving the alien a personality and also introducing the story behind various quests. Mosts `Quest`s will have dialogue upon collection of their reward, and will be unique to the `Quest`.

### Radio Communications Screen
This screen will appear once in the middle of the game when the player successfully makes communication with the rest of humanity. It is functionally identical to the Alien NPC Dialogue Screen, although may be visually distinct.

### Lose Screen
This screen would appear when the player lost the game through failing a main quest (one of the 3 main story quests for Act I, II or III), or running out of oxygen. The text displayed includes a reason for the loss. Here is the displayed text:

> Despite your best efforts \<REASON\>
> 
> Humanity has been lost to the ages.
> 
> Game Over

\<REASON\> is replaced with some reason for the loss. The text for each reason is shown in the next section.

#### Lose Screen Text
```
{SLOW}Despite your best efforts, <REASON>

{WAIT}Humanity has been lost to the ages.

{COLOUR=RED}Game Over
```

The reason text for each cause of loss are:
- Oxygen supply reaching 0:
```
your oxygen supply dwindles,
and so does humanity's hope for survival.
```
- Failure of the Act I main quest:
```
you failed to gain the Alien's trust in time,
and so you were removed from the crash landing site.
```
- Failure of the Act II main quest:
```
you failed to contact the rest of humanity in time,
leaving you stranded and alone on an Alien world.
```
- Failure of the Act III main quest:
```
you failed to make the planet liveable for humanity,
leading what remains of the human race to their doom.
```

If an invalid reason is provided, then the text `Error Unknown Reason for Defeat` will be displayed in place of a reason.

### Win Screen
This screen will show a message saying that the player has won, and will have a button to return the player to the main menu. Here is the displayed text:

> After all of your valiant efforts, humanity has landed on the planet, a place they may yet get to call home.
> 
> “Impressive, Human!” Jarrael exclaims.
> 
> You have aided in humanity’s escape from earth and have ensured their survival in ALPHA CENTAURI, for the time being…

#### Win Screen Text
```
{SLOW}{WAIT}After all of your valiant efforts, humanity has landed on the planet, a place they may yet get to call home.

{WAIT}"Impressive, Human!" Jarrael exclaims.

{WAIT}You have aided in humanity's escape from earth and have ensured their survival in {COLOR=#3ABE88}ALPHA CENTAURI{COLOR=WHITE}, {WAIT}for the time being...
```

# Act I
This act of the game serves as both an introduction to the story and the basic mechanics of the game.

The main quest for this act is `An Agreement`, which is triggered by an `AutoQuest` whose reward is collected as soon as the player spawns in (see `First Contact`).

Here is a diagram giving an overview of the `Quest` progression for this act:

![Act I Quest Progression](https://github.com/UQcsse3200/2023-studio-1/assets/74129467/21804f75-0503-4a0e-9e1f-47885b4b0c26)

## First Contact
This is an `AutoQuest` which is accepted as soon as the player spawns in.

### Details
Type: `AutoQuest`

Rewards: Dialogue Screen (see next section), `Shovel` Item, `Clearing Your Mess` and `An Agreement` Quests Accepted

#### Dialogue
> As you come to consciousness, you notice a towering ALIEN CREATURE with what you can only describe as a vicious scowl standing over you. “WHAT HAVE YOU DONE!!! CLEAR THIS MESS UP AT ONCE, OR THERE WILL BE CONSEQUENCES!!!”

`As you come to consciousness, you notice a towering {COLOR=#76428A}ALIEN CREATURE{COLOR=WHITE} with what you can only describe as a vicious scowl standing over you. {SHAKE}"WHAT HAVE YOU DONE!!! {WAIT}CLEAR THIS MESS UP AT ONCE, OR {COLOR=RED}THERE WILL BE CONSEQUENCES{COLOR=WHITE}!!!"{ENDSHAKE}`

## Clearing Your Mess
This is a `ClearDebrisQuest` which is accepted upon collecting the reward from `First Contact`. The player needs to clear the debris spawned around the crashed space ship and talk to the Alien NPC to get the next quest (`Sowing Your First Seeds`).

### Details
Type: `ClearDebrisQuest`

Task: Clear 15 `ShipDebris` entities using the `Shovel Item` (received in `First Contact`)

Rewards: Dialogue Screen, `Hoe` Item, `Cosmic Cob Seed` Item (x6), `Sowing the First Seeds` Quest Accepted

#### Dialogue
> “Good. But your “landing” has completely destroyed my crops! Take this HOE and these SEEDS and start replanting the crops you so viciously destroyed!”

`"Good. But your {WAIT}"landing"{WAIT} has {SHAKE}completely{ENDSHAKE} destroyed my crops! {WAIT}Take this {COLOR=#76428A}HOE{COLOR=WHITE} and these {COLOR=#76428A}SEEDS{COLOR=WHITE} and start replanting the crops you so viciously destroyed!"`

## Sowing Your First Seeds
This is a `PlantInteractionQuest` (with interaction type `PLANT_CROP`) which is accepted upon collecting the reward from `Clearing Your Mess`. The player needs to plant 6 of the cosmic cob seeds given to the player in `Clearing Your Mess`, and talk to the Alien NPC to get the next quest (`Reaping Your Rewards`).

### Details
Type: `PlantInteractionQuest` (using interaction type `PLANT_CROP`)

Task: Plant 6 `Cosmic Cob Seed`s on crop tiles created using the `Hoe` (seeds given in `Clearing Your Mess`)

Rewards: Dialogue Screen, `Scythe` Item, `Watering Can` Item, `Reaping your Rewards` Quest Accepted

#### Dialogue
> “Impressive. I see that you can follow basic instructions. I understand that you probably didn’t intend to crash here. I will let you stay, as long as you can prove yourself worthy of staying. I have a few more tasks for you to repair my work area, and only then might I consider helping you.”

`"Impressive. {WAIT}I see that you can follow basic instructions. {WAIT}I understand that you probably didn't {WAIT}intend{WAIT} to crash here. {WAIT}I will let you stay, as long as you can prove yourself worthy of staying. {WAIT}I have a few more tasks for you to repair my work area, and only then might I consider helping you."`

## Reaping Your Rewards
This is a `PlantInteractionQuest` (with interaction type `HARVEST_CROP`) which is accepted upon collecting the reward from `Sowing Your First Seeds`. The player needs to tend to and eventually harvest the 6 cosmic cob given to the player in `Sowing Your First Seeds`, and talk to the Alien NPC to get the next quest (`Making Friends`).

### Details
Type: `PlantInteractionQuest` (using interaction type `HARVEST_CROP`)

Task: Tend to the 6 `Cosmic Cob` plants using the `Watering Can` and harvest them with the `Scythe`

Rewards: Dialogue Screen, `Sprinkler` Item (x2), `Sprinkler Pump` Item (sprinkler item quantities to be decided by team 1), `Making Friends` Quest Accepted

#### Dialogue
> “Good job. You have proven capable of tending to crops. But in isolation, that means nothing. Now prove to me that you can use the fruits of your labour for the benefit of this planet. You may have noticed some COW LIKE CREATURES roaming about - show me you can gain their trust.” You are suspicious that this ANGRY ALIEN CREATURE knows of cows…

`"Good job. {WAIT}You have proven capable of tending to crops. {WAIT}But in isolation, that means nothing. {WAIT}Now prove to me that you can use the fruits of your labour for the benefit of this planet. {WAIT}You may have noticed some {COLOR=#76428A}COW LIKE CREATURES{COLOR=WHITE} roaming about - show me you can gain their trust." {WAIT}You are suspicious that this {COLOR=#76428A}ANGRY ALIEN CREATURE{COLOR=WHITE} knows of cows...`

## Making Friends
This is a `TameAnimalsQuest` which is accepted upon collecting the reward from `Reaping Your Rewards`. The player needs to tame an animal using the cow food collected from harvesting the cosmic cob as in `Reaping Your Rewards`, and talk to the Alien NPC to get the next quest (`Fertilising Fiesta`).

### Details
Type: `TameAnimalsQuest`

Task: Tame 1 animal (`Cow`) using the harvested `Cosmic Cob`

Rewards: Dialogue Screen, `Fertilising Fiesta` Quest Accepted

#### Dialogue
> “You are beginning to understand… Treat this planet well, and it will treat you well in return.” Memories of a shattered Earth and a sky alight cloud your vision. You snap back to now. “You may have noticed the KIND OFFERINGS our fauna provide. Maybe you could try to use them?”

`"You are beginning to understand... {WAIT}Treat this planet well, and it will treat you well in return." {WAIT}Memories of a shattered Earth and a sky alight cloud your vision. {WAIT}You snap back to now. {WAIT}"You may have noticed the {COLOR=#76428A}KIND OFFERINGS{COLOR=WHITE} our fauna provide. {WAIT}Maybe you could try to use them?"`

## Fertilising Fiesta
This is a `FertiliseCropTilesQuest` which is accepted upon collecting the reward from `Making Friends`. The player needs to use the fertiliser from a tamed cow to fertilise a crop tile, and talk to the Alien NPC to get the next quest (`Aliens Attack`).

### Details
Type: `FertilisingFiesta`

Task: Fertilise a crop tile using `Fertiliser` dropped from a tamed cow

Rewards: Dialogue Screen, `Space Snapper Seed` Item (x2), `Weapon` Item, `Fence` Item (x20), `Gate` Item (x3), Triggers a wave of hostile enemies to spawn, Triggers passive hostile enemy spawning, `Aliens Attack` Quest Accepted

#### Dialogue
> “It seems like you’re getting the hang of this. There’s only one more thing you must do, before I know to trust you. Some of our wildlife are not so kind. In particular, there are 3 HOSTILE CREATURES we consider pests. Take this WEAPON, and defend our work. I will also give you this SPACE SNAPPER SEED. When grown, the SPACE SNAPPER will happily munch on any creatures nearby, even non-hostile creatures.”

`"It seems like you're getting the hang of this. {WAIT}There's only one more thing you must do, before I know to trust you. {WAIT}Some of our wildlife are {COLOR=RED}not so kind{COLOR=WHITE}. {WAIT}In particular, there are 3 {COLOR=#76428A}HOSTILE CREATURES{COLOR=WHITE} we consider pests. {WAIT}Take this {COLOR=#76428A}WEAPON{COLOR=WHITE}, and defend our work. {WAIT}I will also give you this {COLOR=#76428A}SPACE SNAPPER SEED{COLOR=WHITE}. {WAIT}When grown, the {COLOR=#76428A}SPACE SNAPPER{COLOR=WHITE} will happily munch on any creatures nearby, even non-hostile creatures."`

## Aliens Attack
This is a `ManageHostilesQuest` which is accepted upon collecting the reward from `Fertilising Fiesta`. The player needs to kill 5 hostile creatures using either a fully grown `Space Snapper` plant or the `Weapon` (both gained in `Fertilising Fiesta`), and talk to the Alien NPC.

### Details
Type: `ManageHostilesQuest`

Task: Defeat 5 hostile alien creatures by letting them be eaten by fully grown `Space Snapper` plants or by using your `Weapon`

Rewards: Dialogue Screen, `Hammer Plant Seed` Item, `Aloe Vera Seed` Item

#### Dialogue
> "Impressive. I see you've inherited your species' aggressive tendencies. Now that you've shown you can be trusted, there is more I must reveal to you. Come back and speak to me when you are ready. In the mean time, take these 3 boons. The ALOE VERA plant produces a nectar which can heal you. The HAMMER PLANT heals nearby creatures and plants when fully grown. This GUN might make dealing with hostile creatures easier."

`"Impressive. {WAIT}I see you've inherited your species' aggressive tendencies. {WAIT}Now that you've shown you can be trusted, there is more I must reveal to you. {WAIT}Come back and speak to me when you are ready. {WAIT}In the mean time, take these 3 boons. {WAIT}The {COLOR=#76428A}ALOE VERA{COLOR=BLACK} plant produces a nectar which can heal you. {WAIT}The {COLOR=#76428A}HAMMER PLANT{COLOR=BLACK} heals nearby creatures and plants when fully grown. {WAIT}This {COLOR=#76428A}GUN{COLOR=BLACK} might make dealing with hostile creatures easier."`

## An Agreement
This is a `MainQuest` which is accepted upon collecting the reward from `First Contact`. The player needs to complete `Clearing Your Mess`, `Sowing Your First Seeds`, `Reaping Your Rewards`, `Making Friends`, `Fertilising Fiesta` and `Aliens Attack`, and talk to the Alien NPC to get the next quest (`Connection`).

### Details
Type: `MainQuest`

Duration: 3 Days

Task: Complete and collect the rewards for `Clearing Your Mess`, `Sowing Your First Seeds`, `Reaping Your Rewards`, `Making Friends`, `Fertilising Fiesta` and `Aliens Attack`

Rewards: Dialogue Screen, `Light` Item (x8), `Chest` Item, `Connection` Quest Accepted.
#### Dialogue
> For the first time since your landing, the ALIEN CREATURE’s vicious scowl fades. “I apologise for my initial hostility. My name is Jarrael. I am- was a member of the Karreshiq people. I was sent here for a special purpose, after The Night of the Black Sun. Our people had interacted with your civilization many millennia ago, but we found a home here after we were driven out. So imagine my shock when you came crashing down from the sky. What happened?” You begin to explain your predicament to Jarrael…

`For the first time since your landing, the {COLOR=#76428A}ALIEN CREATURE{COLOR=WHITE}'s vicious scowl fades. {WAIT}"I apologise for my initial hostility. {WAIT}My name is Jarrael. {WAIT}I am- {WAIT}was a member of the Karreshiq people. {WAIT}I was sent here for a special purpose, after {COLOR=RED}The Night of the Black Sun{COLOR=WHITE}. {WAIT}Our people had interacted with your civilisation many millennia ago, but we found a home here after we were {COLOR=RED}driven out{COLOR=WHITE}. {WAIT}So imagine my shock when you came crashing down from the sky. {WAIT}What happened?" {WAIT}You begin to explain your predicament to Jarrael...`

# Act II
This act of the game serves as an introduction to Ship Repairs, but generally gives the player more freedom to do as they wish.

The main quest for this act is `Making Contact`, which is triggered by an `AutoQuest` whose reward is collected as soon as the player completes `An Agreement` from Act I (see `Connection`).

Here is a diagram giving an overview of the `Quest` progression for this act:

![Act II Quest Progression](https://github.com/UQcsse3200/2023-studio-1/assets/74129467/91d5bfd8-8045-4c02-8ff0-fe3199deb347)

The original quest plan for Team 2's Act II quest additions can be found at the bottom of the page.

## Connection
This is an `AutoQuest` which is accepted upon collecting the reward from `An Agreement`.

### Details
Type: `AutoQuest`

Rewards: Dialogue Screen, `Deadly Nightshade Seed` Item (x3), `Making Contact` and `Home Sick` Quests Accepted

#### Dialogue
> As you finish explaining your crash landing, you warn Jarrael that if you aren't able to make contact with your people within 6 DAYS, they will leave this planet's orbit, making reaching them again nearly impossible. "Hmm... This is indeed a grave issue. I will need some time to think of a possible solution. {WAIT}In the mean time, I have a favour to ask. The NIGHTSHADE produces BERRIES which are damaging to fleshy creatures such as you, but they are a delicacy to our people, and those ASTROLOTLS floating around the place. Here are some SEEDS. Come back to me when you have harvested them, and I should have thought of a solution by then."

`As you finish explaining your crash landing, you warn Jarrael that if you aren't able to make contact with your people within {COLOR=#3ABE88}6 DAYS{COLOR=BLACK}, they will leave this planet's orbit, making reaching them again nearly impossible. {WAIT}"Hmm... {WAIT}This is indeed a grave issue. {WAIT}I will need some time to think of a possible solution. {WAIT}In the mean time, I have a favour to ask. {WAIT}The {COLOR=#76428A}NIGHTSHADE{COLOR=BLACK} produces {COLOR=#76428A}BERRIES{COLOR=BLACK} which are damaging to fleshy creatures such as you, but they are a delicacy to our people, and those {COLOR=#76428A}ASTROLOTLS{COLOR=BLACK} floating around the place. {WAIT}Here are some {COLOR=#76428A}SEEDS{COLOR=BLACK}. {WAIT}Come back to me when you have harvested them, and I should have thought of a solution by then."`

## Home Sick
This is a `PlantInteractionQuest` (with interaction type `HARVEST_CROP`) which is accepted upon collecting the reward from `Connection`. The player needs to tend to and eventually harvest the 3 deadly nightshade given to the player in `Connection`, and talk to the Alien NPC to get the next quest (`Ship Repairs`).

### Details
Type: `InventoryStateQuest`

Task: Collect 9x `Deadly Nightshade Berries` by harvesting the 3x `Deadly Nightshade` plants, and have them in your inventory

Rewards: Dialogue Screen, `Ship Part` Item (x3), `Ship Repairs` Quest Accepted, the 9x `Deadly Nightshade Berries` are removed from the inventory

#### Dialogue
> Jarrael takes the BERRIES you harvested, and consumes them. “Ah… It reminds me of our life here before The Night of the Black Sun”. Jarrael’s eyes seem to trail off for a moment, before focussing again. “I’ve thought of a solution to your issue. Your SHIP is in need of repair, that much is clear. I don’t think we will be able to get it space-worthy in time, but maybe I could work on repairing your SHIP’s radio communications device. Take a few SHIP PARTS that you cleaned up when we first met, and see if you can make a start.”

`Jarrael takes the {COLOR=#76428A}BERRIES{COLOR=WHITE} you harvested, and consumes them. {WAIT}"Ah... It reminds me of our life here before {COLOR=RED}The Night of the Black Sun{COLOR=WHITE}". {WAIT}Jarrael's eyes seem to trail off for a moment, before focussing again. {WAIT}"I've thought of a solution to your issue. {WAIT}Your {COLOR=#76428A}SHIP{COLOR=WHITE} is in need of repair, that much is clear. {WAIT}I don't think we will be able to get it space-worthy in time, but maybe I could work on repairing your {COLOR=#76428A}SHIP{COLOR=WHITE}'s radio communications device. {WAIT}Take a few {COLOR=#76428A}SHIP PARTS{COLOR=WHITE} that you cleaned up when we first met, and see if you can make a start."`

## Ship Repairs
This is a `ShipRepairQuest` which is accepted upon collecting the reward from `Home Sick`. The player needs to use the 3 ship parts given in `Home Sick` to repair the ship, and talk to the Alien NPC to get the next quests (`Bringing It All Together` and `Part Finder I`).

### Details
Type: `ShipRepairQuest`

Task: Repair the `Ship` using the 3 `Ship Parts` given in `Home Sick`

Rewards: Dialogue Screen, `Clue` Item, `Bringing It All Together` and `Part Finder I` Quest Accepted

#### Dialogue
> “Well done. Now I can get started on repairing your radio. Keep repairing the SHIP, and come to me when you have added enough SHIP PARTS. By the way, I've found some more stray pieces of debris.” Jarrael takes out a piece of paper with a rough sketch of the nearby area. "I've marked out the general area, go there and clean up anything you find. You might find more spare parts to repair your ship."
	
`"Well done. {WAIT}Now I can get started on repairing your radio. {WAIT}Keep repairing the {COLOR=#76428A}SHIP{COLOR=BLACK}, and come to me when you have added enough {COLOR=#76428A}SHIP PARTS{COLOR=BLACK}. {WAIT}By the way, I've found some more stray pieces of debris." Jarrael takes out a piece of paper with a rough sketch of the nearby area. {WAIT}"I've marked out the general area, go there and clean up anything you find. You might find more spare parts to repair your ship."`

## Part Finder I
This is a `ShipRepairQuest` which is accepted upon collecting the reward from `Ship Repairs`. The player needs to find the spot indicated in the `Clue` Item given in `Ship Repairs`, dig up a `Ship Part` and then use it to repair the `Ship`. Then talk to the Alien NPC to get the next quest (`Space Debris`).

### Details
Type: `ShipRepairQuest`

Task: Follow the directions from the `Clue` Item and dig up a `Ship Part` and use it to repair the `Ship`. 

Rewards: Dialogue Screen, `Clue` Item, `Space Debris` Quest Accepted

#### Dialogue
> As you return to Jarrael, a bright flash in the sky catches your attention. "Well, it seems like some stray space debris has just broken through the atmosphere..." Both of you watch as the burning trail of debris slowly descends to the planet's surface in the south. "What a perfect opportunity! You should go over and check it out. Bring me back whatever wreckage you can find and I'll try my best to make them usable for repairs."

`As you return to Jarrael, a bright flash in the sky catches your attention. {WAIT}"Well, it seems like some stray space debris has just broken through the atmosphere..." {WAIT}Both of you watch as the burning trail of debris slowly descends to the planet's surface in the south. {WAIT}"What a perfect opportunity! You should go over and check it out. Bring me back whatever wreckage you can find and I'll try my best to make them usable for repairs."`

## Space Debris
This is a `SpaceDebrisQuest`, where the player has to search for the wreckage site in the south. Once the site is found, a certain amount of debris must be cleared before returning to Jarrael and completing the quest. 

### Details
Type: `SpaceDebrisQuest`

Task: Clear the `Ship Debris` at the wreckage site.

Rewards: Dialogue Screen, `Ship Part` Item (5x)

### Dialogue
> "Lucky for you there's quite a few salvageable pieces from this wreckage. Here, I've cleaned them up for you. This should help with repairs." The alien hands you a hefty number of ship parts before continuing. "You might have also noticed some strange creatures appearing from the wreckage. They are SHIP EATERS. They'll start eating away at your ship if you let them get too close. If they eat too much of your ship, just bring me some HAMMER FLOWERS and I can get you more SHIP PARTS."

`"Lucky for you there's quite a few salvageable pieces from this wreckage. Here, I've cleaned them up for you. This should help with repairs."{WAIT}The alien hands you a hefty number of ship parts before continuing. {WAIT}"You might have also noticed some strange creatures appearing from the wreckage. They are SHIP EATERS. They'll start eating away at your ship if you let them get too close. {WAIT}If they eat too much of your ship, just bring me some HAMMER FLOWERS and I can get you more SHIP PARTS."`

## No Parts?
This is a recursive `InventoryStateQuest` that allows the player to trade in 3 `Hammer Flower` Items for a `Ship Part` Item in case the player needs more parts to fully repair the ship.

### Details:
Type: `InventoryStateQuest`

Task: Trade 3 `Hammer Flower`s for 1 `Ship Part`

Rewards: Dialogue Screen, a `Ship Part` Item, `No Parts?` Quest Accepted

### Dialogue
> No parts? :(

`No parts? :(`


## Bringing It All Together
This is a `ShipRepairQuest` which is accepted upon collecting the reward from `Ship Repairs`. The player needs to use ship parts found by digging up special tiles in-game to repair the ship, and talk to the Alien NPC.

### Details:
Type: `ShipRepairQuest`

Task: Add 7 `Ship Part`s to the `Ship`

Rewards: Dialogue Screen

### Dialogue
> “Nice work. The SHIP is fully repaired - the radio should be working now. Come speak to me when you are ready to attempt to make contact with your people.”

`"Nice work. {WAIT}The {COLOR=#76428A}SHIP{COLOR=WHITE} is fully repaired - the radio should be working now. {WAIT}Come speak to me when you are ready to attempt to make contact with your people."`

## Making Contact
This is a `MainQuest` which is accepted upon collecting the reward from `Connection`. The player needs to complete `Home Sick`, `Ship Repairs` and `Bringing It All Together`, and talk to the Alien NPC to get the next quest (`An Imminent Threat`).

### Details:
Type: `MainQuest`

Duration: 6 Days

Task: Complete and collect the rewards for `Home Sick`, `Ship Repairs`, `Part Finder I`, `Space Debris` and `Bringing It All Together`

Rewards: Dialogue Screen, `An Imminent Threat` Quest Accepted

### Dialogue
> Jarrael ushers you into your SHIP, where your radio device currently sits. A faint crackle emanates from the radio as it turns on. You tune it to the MOTHERSHIP’s frequency. A distant voice is transmitted from the radio, “Hello? Hello? Is this STATIC? The SOLAR SURGE which caused your crash wiped out some of our life support systems. We predict an increase in SOLAR SURGE activity over the next 9 DAYS. We need to be able to land on your planet and survive without life support, or humanity may be lost!” STATIC begins to take over the radio, as a powerful SOLAR SURGE hits you…

`Jarrael ushers you into your {COLOR=#76428A}SHIP{COLOR=WHITE}, where your radio device currently sits. {WAIT}A faint crackle emanates from the radio as it turns on. {WAIT}You tune it to the {COLOR=#3ABE88}MOTHERSHIP{COLOR=WHITE}'s frequency. {WAIT}A distant voice is transmitted from the radio, {WAIT}"Hello? {WAIT}Hello? {WAIT}Is this {SHAKE}--STATIC--{ENDSHAKE}? The {COLOR=#3ABE88}SOLAR SURGE{COLOR=WHITE} which caused your crash wiped out some of our life support systems. {WAIT}We predict an increase in {COLOR=#3ABE88}SOLAR SURGE{COLOR=WHITE} activity over the next {COLOR=#3ABE88}9 DAYS{COLOR=BLACK}. {WAIT}We need to be able to land on your planet and survive without life support, or {COLOR=RED}humanity may be lost{COLOR=WHITE}!" {SHAKE}--STATIC--{ENDSHAKE} begins to take over the radio, as a powerful {COLOR=#3ABE88}SOLAR SURGE{COLOR=WHITE} hits you...`

# Act III
This act of the game finishes introducing all in-game mechanics to the player, and gives them the freedom to do as they wish, with only 1 overall goal remaining (to increasing oxygen to 95% by day 15).

The main quest for this act is `Weather the Storm`, which is triggered by an `AutoQuest` whose reward is collected as soon as the player completes `Making Contact` from Act II (see `An Imminent Threat`).

Here is a diagram giving an overview of the `Quest` progression for this act:

![Act III Quest Progression](https://github.com/UQcsse3200/2023-studio-1/assets/74129467/112be56d-dfc7-4684-8350-012d1a284370)

## An Imminent Threat
This is an `AutoQuest` which is accepted upon collecting the reward from `An Agreement`.

### Details
Type: `AutoQuest`

Rewards: Dialogue Screen, `Atomic Algae Seed` Item (x3), `Air and Algae`, `Stratospheric Sentinel` and `Weather the Storm` Quests Accepted, and 4 severe `SolarSurge`s are queued (one immediately, one in 5 days, one in 10 days, and one in 13 days)

#### Dialogue
> You let out a cry of desperation, as the fate of humanity now rests in your hands. Jarrael puts a hand on your shoulder. “I have an idea. I was sent here to cultivate a very special type of plant, the ATOMIC ALGAE. It is a very strong photosynthesiser, and we were going to use it to reverse the negative affects of The Night of the Black Sun. If you plant and cultivate enough of them, you should be able to manifestly increase the oxygen content of our atmosphere, and make the planet survivable for your kind. I believe I only have a few SEEDS to spare, so make sure you treat them well.”

`You let out a cry of desperation, as the fate of humanity now rests in your hands. {WAIT}Jarrael puts a hand on your shoulder. {WAIT}"I have an idea. {WAIT}I was sent here to cultivate a very special type of plant, the {COLOR=#76428A}ATOMIC ALGAE{COLOR=WHITE}. {WAIT}It is a very strong photosynthesiser, and we were going to use it to reverse the negative affects of {COLOR=RED}The Night of the Black Sun{COLOR=WHITE}. {WAIT}If you plant and cultivate enough of them, you should be able to manifestly increase the oxygen content of our atmosphere, and make the planet survivable for your kind. {WAIT}I believe I only have a few {COLOR=#76428A}SEEDS{COLOR=WHITE} to spare, so make sure you treat them well."`

## Air and Algae
This is a `PlantInteractionQuest` (with interaction type `PLANT_CROP`) which is accepted upon collecting the reward from `An Imminent Threat`. The player needs to plant 3 of the atomic algae seeds given to the player in `An Imminent Threat`, and talk to the Alien NPC.

### Details
Type: `PlantInteractionQuest` (using interaction type `PLANT_CROP`)

Task: Plant 3 `Atomic Algae Seed`s

Rewards: Dialogue Screen, `Atomic Algae Seed` Item (x2)

#### Dialogue
> “Keep at it. If your people are to survive the coming SOLAR SURGES, you will need to ensure the relative oxygen content of atmosphere is above 95% on the day they land. I have found a few more seeds to spare. Come to me on the day of your people’s arrival when the oxygen is high enough, and I can help you signal them for landing. Good luck!”

`"Keep at it. {WAIT}If your people are to survive the coming {COLOR=#3ABE88}SOLAR SURGES{COLOR=WHITE}, you will need to ensure the relative oxygen content of atmosphere is above 95% on the day they land. {WAIT}I have found a few more seeds to spare. {WAIT}Come to me on the day of your people's arrival when the oxygen is high enough, and I can help you signal them for landing. {WAIT}Good luck!"`

## Stratospheric Sentinel
This is an `OxygenLevelQuest` which is accepted upon collecting the reward from `An Imminent Threat`. The player needs to get the oxygen level of the game area up to above 95% after 14.5 days from the collection of the `An Imminent Threat` quest’s reward, and talk to the Alien NPC.

### Details
Type: `OxygenLevelQuest`

Task: Get the `OxygenLevel` of the game area up to above 95% after 14.5 days from the collection of the `An Imminent Threat` quest’s reward

Rewards: Dialogue Screen

#### Dialogue
> “Well done! You have your people one more chance at survival. Come with me, let us use your ship to signal the others for landing. I hope our people can help each other rebuild what we each have lost.”

`"Well done! {WAIT}You have your people one more chance at survival. {WAIT}Come with me, let us use your ship to signal the others for landing. {WAIT}I hope our people can help each other rebuild what we each have lost."`

## Weather the Storm
This is a `MainQuest` which is accepted upon collecting the reward from `An Imminent Threat`. The player needs to complete `Air and Algae` and `Stratospheric Sentinel`, and talk to the Alien NPC to win the game.

### Details:
Type: `MainQuest`

Duration: 15 Days

Task: Complete and collect the rewards for `Air and Algae` and `Stratospheric Sentinel`

Rewards: Win Screen is Triggered (Game Over)

# Team 2's Act II Quests Original Plan

SHIP QUESTS (Starting Part II):

Stage 0 - 0 parts
Home Sick: reward 3 ship parts

Stage 1 - 2 parts added total | UNLOCK LIGHT
Ship Repairs: reward 1 ship part clue

Stage 2 - 4 parts added total 
ADD QUEST:
Quest for players to use ship clues and dig them up
Add event that ship clue has been dug up for this
Reward is plant/sprinkler/whatever AND 1 ship part + 1 ship part clue

Stage 3 - 6 parts added total | UNLOCK BED

ADD QUEST (Potentially multiple similar ones):
Space debris quest
Keep in mind ship eater - the player NEEDS to have gun by this point
After cleaning the ship debris, reward 4 ship parts (if the ship was damaged, the player has to do repeatable quest)

[UNLOCK REPEATABLE HAMMER REPAIR QUEST - TRADE 3 HAMMER PLANT FOR 1 SHIP PART]

Stage 4 - 8 parts added total

Stage 5 - 10 parts added total [MAX] | UNLOCK TELEPORT

Bringing It All Together completed


