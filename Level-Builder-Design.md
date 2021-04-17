# Overview
The level editor application will allow the user to use certain functionalities such as: drag and drop, buttons, textfields, and potentially scrolling to determine different attributes about certain objects. The level editor will allow the user to set up obstacles, entities, and powerups. For example, the user may select that he wants a freeze powerup to appear 20 seconds into the level at the location: (300,250). This can be done by selecting the freeze powerup, positioning it at (300,250), and then setting its time to appear attribute to 20. The user will also potentially be able to set other level aspects such as difficulty and the time length of the level.

# File Format Section
The level information will be saved to binary files. Each level will start off with either E or M or H, referring to the level's difficulty, if implemented. After that will come a string referring to objects and their attributes; x, y, and appearanceTime(if implemented). Each attribute will be delimited by a comma, and each object will be delimited by a vertical mark, '|'.

## Sample File (Stringified)
EPlayer,452,671,60|Large,222,311,60|Large,700,320,60|Bouncer,92,76,60|Bouncer,803,39,60|HealthGainSmall,620,367,60|

# Links to Classes
[Level Data](https://github.com/bjucps209/spring2021-team4/blob/main/Wave/src/model/Level.java)<br>
[Model Classes](https://github.com/bjucps209/spring2021-team4/tree/main/Wave/src/model)<br>
[Save Method](https://github.com/bjucps209/spring2021-team4/blob/main/Level%20Editor%20app/src/MainWindow.java)<br>
[Load Method](https://github.com/bjucps209/spring2021-team4/blob/main/Wave/src/model/Wave.java)

# Design Review
Joel
4/3/21 at 4:20
Recommended adding a sample file - implemented