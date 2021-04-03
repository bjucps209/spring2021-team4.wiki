# Overview
The Level Builder will allow the user to design a level with the following techniques: drag and drop obstacles, create entities and powerups to populate the level through buttons, drop down lists, and text fields, and potentially set other level aspects such as what will need to be achieved to beat the particular level and the difficulty of the level being designed.

The user will be able drag and drop obstacles, entities, and powerups to be easily placed on the map. Then, through either a scrolling function or the use of text fields, the user can specify information about the selected entity such as its speed, direction (angle for obstacles), and other to-be-desired attributes of the entity. 

# File Format Section
The information from the level designer will be written to a text document. To potentially enable multiple levels to be saved at once, the information for each level will begin with a ##LEVEL, where ## refers which level will precede based on how many levels have been written. After that will be the information about the level, delimited with appropriate headers such as: OBSTACLES- First a 3 digit number about the length of the obstacle string, then all obstacles and information about them here, each delimited by a given word such as NEWOBSTACLE. ENTITIES - First a 3 digit number about the length of the entity string, then all entities and information about entities here, each delimited by a given word such as NEWENTITY. POWERUPS - First a 3 digit number about the length of the powerup string, then all powerups information about powerups here, each delimited by a given word such as NEWPOWERUP. When there is no more information about the level, the level editor would write ##LEVELEND. 

In the case that I decide to switch to dat files, the information will be stringified the same, the individual levels will be delimited differently. For example, the after the ##LEVEL, a 4 digit number will precede describing the length of the information of the level.

Here is an example of a file that has been written to:

01LEVEL042NEWOBSTACLEX=023Y=050NEWOBSTACLEX=000Y=000031NEWENTITYTYPE=TRACKERX=100Y=100031NEWPOWERUPTYPE=FREEZEX=150Y=15001LEVELEND

# Links to Classes
[Level Data](https://github.com/bjucps209/spring2021-team4/blob/main/Wave/src/model/Level.java) <br>
[Model Classes](https://github.com/bjucps209/spring2021-team4/tree/main/Wave/src/model)<br>
[Load/Save Methods](https://github.com/bjucps209/spring2021-team4/blob/main/Wave/src/model/Wave.java)