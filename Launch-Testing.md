The automatic tests run on pushes and pull requests now also includes launch testing - this is an automated script that checks that it is possible to launch the game and start a new save. This was originally added in the #299 PR.

## How to use
### General Usecase
Once #299 is merged, simply push to your branch. This will run automatically through GitHub Actions and provide feedback in the same place as unit tests.

### Running Locally
There should not be much need to run the test locally - all it does is launch through gradle and start a new game. However, if you wish to run it locally, the commands `Xvfb`, `xdotool` and `xwd` need to be available - on Debian and related distributions, you can install these through `sudo apt install xvfb xdotool x11-apps`. 

Running locally (as opposed to github actions) has the benefit that the full game logs are stored - these can be found in game.log. 

## Verifying that the test has run successfully

This should not be necessary, but can be done. Click the 

## Script breakdown
The test can be summarised as such:

1. Creating a virtual X Framebuffer - essentially this is an Xorg server that uses a chunk of memory as a framebuffer instead of a display output. This virtual screen is 1280x1024, with 8-bit colour depth.
2. Launching the game through gradle, storing the stdout as gradle.log and the stderr (where the game outputs its logs) to game.log
3. Wait 35 seconds for gradle to build and launch the game
4. Move mouse to position (640, 417) and click for 'new game' 
5. Wait 10 seconds to ensure the UI has updated to the intro animation
6. Move mouse position to (640,790) and click for 'continue'
7. Wait 35 seconds for world to load.
8. Take a screenshot of the entire (virtual) screen.
9. Kill gradle, the game, Xvfb and any other spawned processes.
10. Check if the string 'Exception' has shown up in the game.log file - if it has, print out the last 30 lines exit with a non-zero exit code.