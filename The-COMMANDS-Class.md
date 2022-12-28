# The Commands Class

The 'Commands' class contains all commands you can access through the Terminal

|Command |Explanation|Coded by|Finished|
|---|---|---|---|
|hunt|see explaination below|@Lingel937|no|
|help|lists all commands|@maulie5 & Lingel937|yes|
|health|prints out your health|@Lingel937|yes|
|heal|heals you if you have a live potion|@Lingel937|no|
|profile|shows everything saved in your Player Charakter|@Lingel937|halfway|
|levelUp|Gives you one level plus. This will be removed if game is done|@Lingel937|Only for testing purposes|
|travel|See explanation below|@Lingel937|Yes|
|showInventory||@maulie5|Yes|


### the hunt() command

To understand the hunt command you have to have a deeper understanding of how enemies, items and locations are linked. Please read that first, else you might get confused.


### The travel() command

Based on your current level, the player can choose between different Location he wants to travel to. Every new level a new location gets unlocked. After the User made his choice by entering the number of the destination, the new destination is saved in the object variable m_oCurrentLocation in the PlayerCharakter.
