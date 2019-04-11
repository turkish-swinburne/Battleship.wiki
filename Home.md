# Welcome to the Battleship wiki!


## List of Functional Issues [by Burak and Saheel] 
### * To deploy a ship on a certain grid player needs to click 3 blocks above the said grid. [Burak]
### * Selecting a different difficulty level makes no difference to the game-play. [Burak]
### * It is not possible to change the directions of the ship at the time of placement of the ships. [Shaeel]
### * Play button sometimes disappears. [Shaeel]
### * The program sometimes counts the clicks where the user has already attacked and increments that into the “Shots". [Shaeel]


### * Cursor not working

The cursor does not seem to be accurately deploying ships as per the needs of the user.

### * Direction buttons not working
The direction buttons do not work while selecting placement of ships
### * Play Button Disappears
The play button sometimes disappears
### * Counts clicks where already attacked
The program sometimes counts the clicks where the user has already attacked and increments that into the “Shots”
### * Grid system
The program’s y-axis is not working. If you click on the 0,0 index, the program considers that as 0,9 for some reason. Stating 0 is X axis(correct) and 9 at Y axis(incorrect) when the user has clicked 0,0
### * “AI Destroyed Enemy Submarine”
If AI wins, the message says “AI destroyed enemy ship” whereas it should say “AI destroyed your ship”
Which gives a better impression.
### * Grid has expanded beyond the graphical squares
If you click outside the grid, you can still assign the ship coordinates.
### * Ships disappear
If a ship is disappeared while allocating it positions on the grid, the play button becomes invisible but it seems as if it is still clickable.

## List of Resources [by Yeo]
* Images
* Fonts
* Sounds
* Panels
* Bundles
* Animation
* highscore.txt : Store the result score locally.

## List of Source Files ( with short description) [by Yeo]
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

## Coding Standards [by Yeo]
* All the classes, methods, and variable are named in PascalCase. 

* The naming of classes are named with noun or noun phrases.

* Comments summary are use to explain each of the functions and files to other people to view it.

* Verticallly align all curly brackets in the codes.

* Do not use "flags" suffixes in enum type names.

## Unused and/or Unnecessary Files [by BB]
* There is an empty folder "tmp" in the root directory.
* There is an unused, nameless file in the root directory.
* SwinGame.ico in Resources is not used.
* splash.png and explotion.png in Resources are not used.  

##  TODO, BUG or FIXME comments [by BB]
Code base checked and no obvious TODO, BUG or FIXME comments was found.

## Room for expansion
### 1. Back Button
The game is lacking a back button
### 2. Sound
The game could use sounds as a way to enhance user experience
### 3. Improve Spelling 
Check grammar, for example it mispells “You destroyed the Pattleship” instead of “You destroyed the Battleship”
### 4. Have more characters to store name
The game only accepts 3 characters to store the highscore instead of the full name. 
## Tools to convert VB to C#
There are many effective ways to convert VB code to C# but the best one was this website I found. It is a very simple technique as you just have to copy and paste your VB code into the editor and then it will output the C# code. The website has been attached below.There are software solutions that can be used as well such as Instant C Sharp Setup
[http://converter.telerik.com/](http://converter.telerik.com/)