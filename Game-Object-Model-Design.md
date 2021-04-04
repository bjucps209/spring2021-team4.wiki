![](https://github.com/bjucps209/spring2021-team4/blob/main/wiki_images/team4UMLFinal.png)

## Wave

The central class of the model. Contains main variables and methods to start everything.

Variables:

* windowWidth: constant of the window width
* windowHeight: constant of the window height
* wave: private instance variable for singleton implementation
* users: list of users that can log in
* highScores: highscore list to be given to HighScore class
* skins: list of customized ship skins 
* mainMenu: Menu instance to use for initialization
* game: Game instance that controls main game activities
* currentShip: users currently selected ship

Methods:

* Wave(): constructor
* gameStart(): starts game
* endGame(): ends game after player death
* loadUser(): loads user to log in
* saveUser(): saves a new user
* getInstance(): gets Singleton instance of this class

## Menu

The class that handles menu actions such as start game, load game, shop, and about

Variables

* menu: holds Singleton implementation of menu
* currentUser: holds currently logged in user
* coins: holds coins for current user

Methods

* Menu(): Constructor
* initialize(): initializes necessary info for the menu
* loadUser(): loads a new user
* getInstance(): gets Singleton instance
* loadCustomLevels(): loads a list of custom levels from the level editor

## Game

Main class for use after Start Game is clicked. Holds info for the game as a whole, not specifics to each level.

Variables

* gameWidth: holds width of the game window (creates border for use with lasers and opening walls because of difference from the actual window)
* gameHeight: holds the height of the game window
* levels: list of Levels for that game
* currentLevel: level the player is currently in progress on
* levelNum: integer representation of the current level for arraylist use

Methods

* Game(width, height): starts a new game instance with given width and height
* initializeLevel(): initializes a new level
* createLevels(): for hardcoding levels until our level editor can do it for us
* nextLevel(): progresses to next level in levels

## Level

This class contains all the info for a single level. This includes the player, enemies and obstacles. This also includes the timer.

Variables

* allObjects: list of all objects currently on the level
* enemies: list of all enemies currently present
* obstacles: list of all the obstacles in the level
* score: the players score to be displayed as time goes on
* player: the player, controlled by the player
* remainingTime: time left which is synced from gui through data bonding

Methods

* Level(): constructor
* createObstacles(): creates obstacles for the level
* spawnPlayer(): spawns the player
* spawnEnemies(): spawns enemies
* start(): starts the level by spawning player, enemies, and obstacles
* stop(): stops the level, clears all objects except the player, and opens a wall for the player to advance through
* openWall(): opens the wall for the player to move through

## User

This class is used for each User that logs in. Contains their unlocked ships and coins, as well as their name.

Variables

* name: holds name that the user logs in with
* coins: holds the number of coins the user has
* ship: holds the users currently selected ship
* isValidUser: used for when the game starts and no user is logged in, where an empty user will be created that is not valid. Is checked before start game will work.

Methods

* User(name): constructor that takes a String for the name to log in with

## HighScore

This class contains a representation of a high score list, with methods for finding an updated list after each game.

Variables

* list: a list of all the highscores

Methods

* HighScore(list): constructs the HighScore object with a list of highscores to display
* compareTo(o): method to compare players and scores to be used to sort by highest score
* sort(): method to sort through players and scores according to compareTo

## GameObject

This class is the parent class for all objects in a game, as well as methods for saving and loading.

Variables

* x: x coordinate of the object
* y: y coordinate of the object
* dx: change in x each update, speed
* dy: change in y each update, speed

Methods

* serialize(): returns a String to be written to a binary file for saving
* deserialize(info): loads a String from a binary file for loading

## Player

The player class is an extension of GameObject and is as a representation of the character the user plays as in the level.

Variables

* health: number of hp (hit points / health) left

Methods

* inherited from GameObject

## EnemyObject

This class extends from GameObject, and is used as the parent class of each enemy. For right now, it is our only enemy class until we add more.

Variables

* type: EnemyTypes that represents which type enemy it is. Will be used later in a constructor to make other children instances.

Methods

* inherited from GameObject

## Obstacle

This class extends GameObject and represents the different obstacles in a level.

Variables

* Inherited from GameObject

Methods

* Inherited from GameObject

## EnemyTypes

An enum class of all enemy types to be used.

Variables

* BOUNCER
* TRACKER
* GHOST
* LASER
* SHAPESHIFTER

See game specification for what each of these enemies do.

Methods

* None

## ShipSkins

This enum contains names for all the different unlockable ship skins. Will be renamed as we feel appropriate.

Variables

* SHIP1
* SHIP2
* SHIP3
* SHIP4
* SHIP5

Methods

* None

Review: Nicholas, 4/3 at 4:41. Clear up dx and dy for enemies and players. Timer element synced with GUI. Implemented.