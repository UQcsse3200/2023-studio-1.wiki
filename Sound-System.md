The Sound System allows you to play background music and sound effects in the game, through the `SoundService`.

See the **How to Play Sounds** section to learn how to play sounds that have already been defined, or read the **`SoundFile`**, **`BackgroundMusicService`** or **`EffectMusicService`** sections to learn more.

# How to Play Sounds
Follow the steps below to play either background music or sound effects. These steps assume that the sounds have been defined in the relevant enums.

## Background Music

## Sound Effects
1. Register the `SoundService` in the `*Screen` class of whatever screen you're playing the sound (This is done by default in the `MainGameScreen`).
```java
ServiceLocator.registerSoundService(new SoundService());
```
2. Load the necessary `SoundFile`s
```java
// Add effects that are needed
List<SoundFile> effects = new ArrayList();
// Replace TractorHonk with whatever sound effect you wish to play
effects.add(EffectSoundFile.TractorHonk);
try {
    ServiceLocator.getSoundService().getEffectsMusicService().loadSounds(effects);
} catch (InvalidSoundFileException e) {
    throw new RuntimeException(e);
}
```
3. Play the sound file
```java
try {
    ServiceLocator.getSoundService().getEffectsMusicService().play(EffectSoundFile.TractorHonk);
} catch (InvalidSoundFileException e) {
    throw new RuntimeException(e);
}
```
4. When disposing the screen, also call dispose on the `EffectsMusicService` to free resources.
```java
ServiceLocator.getSoundService().getEffectsMusicService().dispose()
```

# `SoundService`
This is the parent class which encapsulates the `BackgroundMusicService` and the `EffectsMusicService`. It does not provide any additional functionality of its own. Instead it simplifies access to the two `MusicService`s

The `SoundService` needs to be added to the `ServiceLocator` so that it can be accessed in the game.

```java
ServiceLocator.registerSoundService(new SoundService());
```

Instantiating the SoundService also instantiates the two `MusicService`s.

# `SoundFile`
The `SoundFile` interface is the basis upon which the `BackgroundSoundFile` and `EffectSoundFile` enums are built. It requires classes to provide one function - `getFilePath()` which allows the respective `MusicService` to load the sound file so that it is playable. 

To define a sound that is playable within the game, you need to modify either the `BackgroundSoundFile` or `EffectSoundFile` enums that implement this interface. Using an enum and this interface allows you to decouple the name of the sound that is being played from the underlying file. Using an enum also improves the development experience, as your IDE will autocomplete `SoundFile` names.

`BackgroundSoundFile`s have one additional requirement. When defining a new `BackgroundSoundFile` enum value, you must also assign it a `BackgroundMusicType` which allows playlists/sequences of background music to be played without any additional logic.

# `BackgroundMusicService`

# `EffectsMusicService`
The `EffectsMusicService` handles playback for short (less than or equal to 5s) sound effects that are played from memory. 

All files must ideally be in the WAV format to ensure consistent playback (looping is unstable for other file formats).

There is no limit on the number of sound effects that can be loaded, but loading too many will cause performance issues, so please be judicious.

# `UML Diagram`
The UML diagram for the Sound System shows how the different classes, interfaces and enumerations interact with each other. `EffectsMusicService` and `BackgroundMusicService` both implement `MusicService`, which are both instantiated by `SoundService`. Two enumeration files, `BackgroundSoundFile` and `BackgroundMusicType` are both called within `BackgroundMusicService` as well.

![image](https://github.com/UQcsse3200/2023-studio-1/assets/140556705/636ba226-809d-499c-a731-e68424e3e6cf)
