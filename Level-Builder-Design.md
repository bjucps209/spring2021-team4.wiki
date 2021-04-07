# Overview
The level editor application will allow the user to use certain functionalities such as: drag and drop, buttons, textfields, and potentially scrolling to determine different attributes about certain objects. The level editor will allow the user to set up obstacles, entities, and powerups. For example, the user may select that he wants a freeze powerup to appear 20 seconds into the level at the location: (300,250). This can be done by selecting the freeze powerup, positioning it at (300,250), and then setting its time to appear attribute to 20. The user will also potentially be able to set other level aspects such as difficulty and the time length of the level.

# File Format Section
The level information will be saved to a binary file. To potentially allow for multiple levels to be saved at once, the string that will be converted into bytes will begin with a ##LEVELSTART and end with a ##LEVELEND, where ## stands for the level number. Following the ##LEVELSTART will be a 4 digit number value referring to the length of the level in bytes. The first section inside the delimiters will be a sequence of obstacle information. Information will be saved in a pattern of xvalue,yvalue. Next comes the information about each entity. Information for each entity will be organized as type,xvalue,yvalue,deltaX,deltaY. Next will come the information about each powerup. The information about each powerup will be organized as type,xvalue,yvalue. The three different sections of game objects will be delimited by, for example, BEGINOBSTACLES and ENDOBSTACLES, and each separate 'instance' in a section will be delimited by the character '|'. 

## Sample File (Stringified)
00LEVELSTART0174BEGINOBSTACLES|50,20|200,500|650,430|ENDOBSTACLESBEGINENTITIES|TRACKER,00,00,10,10|GHOST,100,100,5,5|ENDENTITIESBEGINPOWERUPS|FREEZE,40,900|HEALTH,53,1|ENDPOWERUPS00LEVELEND

# Links to Classes
[Level Data](https://github.com/bjucps209/spring2021-team4/blob/main/Wave/src/model/Level.java)<br>
[Model Classes](https://github.com/bjucps209/spring2021-team4/tree/main/Wave/src/model)<br>
[Save Method](https://github.com/bjucps209/spring2021-team4/blob/main/Level%20Editor%20app/src/MainWindow.java)<br>
[Load Method](https://github.com/bjucps209/spring2021-team4/blob/main/Wave/src/model/Wave.java)

# Design Review
Joel
4/3/21 at 4:20
Recommended adding a sample file - implemented