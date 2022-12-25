# The 'PlayerCharakter'

The 'PlayerCharakter' is a class from the Character package, but since he has major differences from enemies, he is listed on his own.

The object s_oPlayerCharakter is generated in the initialization in the 'Game' class, therefore it is refered to as Game.s_oPlayerCharakter. In this whole wiki I will just write PlayerCharakter or short PC. With PlayerCharakter I mean the object, not the class, the class is marked as 'PlayerCharakter'.



# The variables

|Name|Type|Security|Purpose|has getter?|has setter?|
|---|---|---|---|---|---|
|name|String|private|Stores the name (That was typed in at the beginning of the game)|yes|no|
|maxHealth|integer|private|saves the maximum to what the charakter can be healed.|||
|level|integer|private|saves the current level of the PC|yes|yes|
|type|String|private|eather Dwarf, Human, Elve or Wizard.|yes|no|
|health|integer|private|saves the current health of the PC|yes|yes|
|inventory_Object|Inventory|public||no|no|
|inventorySize|integer|private|stores the size of the inventory|||
|expiriencePoints|integer|private|stores the current xp of a user relative to his level.|||
|currentLocation|Location|private|saves the Location the user is currently in.|yes|yes|
|itemObjectArray_Inventory|ArrayList<Item>|public||no|no|


