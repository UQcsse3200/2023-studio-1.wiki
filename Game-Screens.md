# Introduction
The game contains several screen which which implement hte libgdx [ScreenAdapter](https://libgdx.badlogicgames.com/ci/nightlies/docs/api/com/badlogic/gdx/Screen.html) interface.
`GDXGame` contains functionality for transitioning between these screens as it implements the libgdx [Game](https://libgdx.badlogicgames.com/ci/nightlies/docs/api/com/badlogic/gdx/Game.html) interface, and these transitions can be triggered by the current screen.

Within the base game, there are 3 screens: Main Menu Screen, Main Game Screen, and Settings Screen. The starting screen is the Main Menu Screen.

# Usage

## Add a new screen 
Create a new class which implements `ScreenAdaptor`, e.g. NewScreen.

In `GDXGame`
Add `NEW_SCREEN` to `ScreenType` and modify `newScreen`.
```
  private Screen newScreen(ScreenType screenType) {
    switch (screenType) {
      ...
      case NEW_SCREEN:
        return new NewScreen(this);
      ...
    }
  }

  public enum ScreenType {
    MAIN_MENU, MAIN_GAME, SETTINGS, NEW_SCREEN
  }
```

## Switch screen



# Behind the Scenes