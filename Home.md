## Welcome to the Battleship wiki!

## List of Functional Issues

### 1. Hello World


## List of Source Files ( with short description)
* DeploymentController.vb

This files allows the players to control the actions during the deployment phase. The player are able to randomize the deployment as keys are assigned in this file.

* DiscoveryController.vb

This file interact the player decision in the battle phase. It process the players attack and update the scores to the UI at the left.

* EndingGameController.vb

This files manage the interactions at the end of the game. It draws out message when the player wins or loses.

* GameController.vb

This file loads the game and the UI menu. It draws out the screen and control the transition between screens. The file also includes the function to play animation during the battle phase. It handles the user input and interact with the current state of the game.

* GameLogic.vb

The file opens up the game window and load the require files.

* GameResources.vb

This files includes the resources needed in the game such as fonts, images, audios and animation. It also includes method so that these files can be call and loaded into the game.

* GameState.vb

This files includes a enumerator of gamestate.

* HighScoreController.vb

This file controls the high score data by reading and writing to the "highscores.txt" file. If also display the data visually in the game.

* MenuController.vb

The menu controller handles the presentation of the game and user interactions with the main menu, game menu and also the settings menu.

* UtilityFunctions.vb

This files includes a number of methods for drawing with mouse and the interaction of it.

## Unused & Unnecessary Files
* There is an empty folder "tmp" in the root directory.
* There is an unused, nameless file in the root directory.

###  TODO, BUG or FIXME comments
Burak checked and could not find any obvious TODO, BUG or FIXME comments in the code base.


