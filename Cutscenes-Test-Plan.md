# Cutscenes Test Plan
Two test the cutscene system, both the Cutscene class and the CutsceneDisplay component need to be tested to ensure full coverage.

## Cutscene Class
Since there is no branching within the the Cutscene class, only one path needs to be tested. This path involves the instantiation of the Cutscene object, the calling of the spawnCutscene method and then the calling of the endCutscene method at a later when the continue button is pressed in the Cutscene display. The `spawnCutscene` and `endCutscene` methods can be tested by observation since they mostly deal with UI component CutsceneDisplay. However, Junit tests can be implemented to test to see if the `pauseGame` and `unPauseGame` correctly modify the game state as well as using observation.

## CutsceneDisplay Component
Since there is no branching within the the CutsceneDisplay class, only one path needs to be tested