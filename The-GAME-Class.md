# The 'Game' Class

The Game Class contains the main contents of the Game
 ## **initialize();**
In Game.initialize() the following functions will be runned:

### createAllLocations()
This function initializes all Location-functions in ['Locations'](https://github.com/Lingel937/ConsoleGame/wiki/The-Location-Package#The-Locations-Class) 

### createListOfAllItems()


### createCharacter()


### createAllEnemies()


## **run()**

The run function contains the Loop in which the Game really runs. It is really short and only consits of a scanner to scan the next input with a switch to call the functions in [Commands](https://github.com/Lingel937/ConsoleGame/wiki/The-COMMANDS-Class), also it contains a check to check if your health is still above 0 and to end the game in that case.