# Serialization Design
The game will be save in a customize .dat file named with username, using JAVA build in library- DataInputStream and DataOutputStream. The game will load/save the file once the player envoke the correspond save/load button

The first line of file will consist of time in (###)String? form

The second line of file will consist of a number indicate the current level

The third line of file will consist the difficulty level of the game

The fourth line consist a number indicate number of player
The format for player's information comes with username, totalSCore, currentScore, UpLeftXPosition, UpLeftPosition, speed, and additionl affects on the player separate by a colon. Additionally, information for additional affects will be separate by commas within the colons.

The line after player's information consist the number of game Object

The format for game object comes with object type, UpLeftXPosition, UpLeftYposition, direction, speed, and additiona affects on the object, each separate by a colon. Additionally, information for additional affects will be separate by commas within the colons.

The file ends with ENDL#, indicate the end of a files

## Example of saving file data


#problem
1. what if save at the end of game
2. what if powerup are place in user, such as freeze

## url for save/load function and test case
[Save/Load Methods]
https://github.com/cps209-team3/joust/blob/master/JoustGame/JoustModel/GameController.cs

[Unit Tests]
https://github.com/cps209-team3/joust/blob/master/JoustGame/JoustModel/GameControllerTest.cs

Unit Test Load File:
https://github.com/cps209-team3/joust/blob/master/17-42-49.txt
