# Introduction

Audio, e.g. Sounds and music files, can be easily added into the game. There is no single audio service, instead audio can be played when and where needed once loaded by the `ResourceService`.

# Usage

## Example: Sound Effect

1. **Load sound:** Ensure the sound file has been loaded in an active resource batch by the `Resource Service` using `loadSounds()`.
```
private static final String[] soundsToLoad = {"sounds/sound.ogg"};
resourceService.loadSounds(soundsToLoad);
```
2. **Play sound:** Retrieve the sound from the `Resource Service` using `getAsset()`. Configure the playback settings, then use `play()` to play the file.
```
Sound sound = ServiceLocator.getResourceService().getAsset("sounds/sound.ogg", Sound.class);
sound.play();
```

## Example: Background Music

1. **Load music:** Ensure the music file has been loaded in an active resource batch by the `Resource Service` using `loadMusic()`.
```
private static final String[] musicToLoad = {"sounds/music.mp3"};
resourceService.loadMusic(musicToLoad );
```
2. **Play music:** Retrieve the music from the `Resource Service` using `getAsset()`. Configure the playback settings, then use `play()` to play the music.  The following example is set to loop, and to play with volume at 30%.
```
Music music = ServiceLocator.getResourceService().getAsset("sounds/music.mp3", Music.class);
music.setLooping(true);
music.setVolume(0.3f);
music.play();
```

See the libgdx [Sound](https://libgdx.badlogicgames.com/ci/nightlies/docs/api/com/badlogic/gdx/audio/Sound.html) and [Music](https://libgdx.badlogicgames.com/ci/nightlies/docs/api/com/badlogic/gdx/audio/Music.html) docs for more information.