The Sound System allows you to play background music and sound effects in the game, through the `SoundService`.

See the **How to Play Sounds** section to learn how to play sounds that have already been defined, or read the **`SoundFile`**, **`BackgroundMusicService`** or **`EffectMusicService`** sections to learn more.

# How to Play Sounds

# `SoundFile`
The `SoundFile` interface is the basis upon which the `BackgroundSoundFile` and `EffectSoundFile` enums are built. It requires classes to provide one function - `getFilePath()` which allows the respective `MusicService` to load the sound file so that it is playable. 

To define a sound that is playable within the game, you need to modify either the `BackgroundSoundFile` or `EffectSoundFile` enums that implement this interface. Using an enum and this interface allows you to decouple the name of the sound that is being played from the underlying file. Using an enum also improves the development experience, as your IDE will autocomplete `SoundFile` names.

`BackgroundSoundFile`s have one additional requirement. When defining a new `BackgroundSoundFile` enum value, you must also assign it a `BackgroundMusicType` which allows playlists/sequences of background music to be played without any additional logic.

# `BackgroundMusicService`

# `EffectsMusicService`

# `UML Diagram`
The UML diagram for the Sound System shows how the different classes, interfaces and enumerations interact with each other. `EffectsMusicService` and `BackgroundMusicService` both implement `MusicService`, which are both instantiated by `SoundService`. Two enumeration files, `BackgroundSoundFile` and `BackgroundMusicType` are both called within `BackgroundMusicService` as well.

![image](https://github.com/UQcsse3200/2023-studio-1/assets/140556705/636ba226-809d-499c-a731-e68424e3e6cf)
