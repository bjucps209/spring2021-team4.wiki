# Overview
The level editor application will allow the user to use certain functionalities such as: drag and drop, buttons, textfields, and potentially scrolling to determine different attributes about certain objects. The level editor will allow the user to set up obstacles, entities, and powerups. For example, the user may select that he wants a freeze powerup to appear 20 seconds into the level at the location: (300,250). This can be done by selecting the freeze powerup, positioning it at (300,250), and then setting its time to appear attribute to 20. The user will also potentially be able to set other level aspects such as difficulty and the time length of the level.

# File Format Section
The information from the level designer will be written to a text document. The information for each level will begin with a ##LEVEL, where ## refers which level will precede based on how many levels have been written. After that will be the information about the level, delimited with appropriate headers such as: OBSTACLES- First a 3 digit number about the length of the obstacle string, then all obstacles and information about them here, each delimited by a given word such as NEWOBSTACLE. ENTITIES - First a 3 digit number about the length of the entity string, then all entities and information about entities here, each delimited by a given word such as NEWENTITY. POWERUPS - First a 3 digit number about the length of the powerup string, then all powerups information about powerups here, each delimited by a given word such as NEWPOWERUP. When there is no more information about the level, the level editor would write ##LEVELEND. 

Here is an example of a file that has been written to:

01LEVEL042NEWOBSTACLEX=023Y=050NEWOBSTACLEX=000Y=000031NEWENTITYTYPE=TRACKERX=100Y=100031NEWPOWERUPTYPE=FREEZEX=150Y=15001LEVELEND

In the case that I decide to switch to dat files, the information will be stringified the same, the individual levels will be delimited differently. For example, the after the ##LEVEL, a 4 digit number will precede describing the length of the information of the level.

# Links to Classes
[Level Data](https://github.com/bjucps209/spring2021-team4/blob/main/Wave/src/model/Level.java)<br>
[Model Classes](https://github.com/bjucps209/spring2021-team4/tree/main/Wave/src/model)<br>
[Load/Save Methods](https://github.com/bjucps209/spring2021-team4/blob/main/Wave/src/model/Wave.java)