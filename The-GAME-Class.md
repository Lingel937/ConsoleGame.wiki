# The 'Game' Class

The Game Class contains the main contents of the Game
 ## **initialize();**
In Game.initialize() the following functions will be runned:

### createAllLocations()
This function initializes all Location-functions in ['Locations'](https://github.com/Lingel937/ConsoleGame/wiki/The-Location-Package#The-Locations-Class) 

### createListOfAllItems()


### createCharacter()
The createCharacter function starts by asking the user for his name, and saves it in a temporary string. Afterwards the user is asked what class his character is supposed to be. He can choose between the following by entering the number:
1.  Elve
2.  Human
3.  Wizard
4.  Dwarf

Based on what the user chose, a new [PlayerCharacter](https://github.com/Lingel937/ConsoleGame/wiki/The-PlayerCharakter) with the already entered name and attributes matching to its class will be created.

### createAllEnemies()
This function initializes all Location-functions in ['Enemies'](https://github.com/Lingel937/ConsoleGame/wiki/The-Enemy-Package#The-Enemies-Class) 

## **run()**

The run function contains the Loop in which the Game really runs. It is really short and only consits of a scanner to scan the next input with a switch to call the functions in [Commands](https://github.com/Lingel937/ConsoleGame/wiki/The-COMMANDS-Class), also it contains a check to check if your health is still above 0 and to end the game in that case.