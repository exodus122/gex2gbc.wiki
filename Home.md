Gex: Enter the Gecko is a 1024kb rom, so it is made up of 64 (0x40) memory banks of size 16kb. The 64 banks are labeled 0x0 through 0x3f. A list of the files contained in each bank can be found at "/src/game.asm". There is a visual representation of the contents of each bank at "/tools/gex2.png".

## Code banks

Banks 0, 1, 2, 4, a, b, 21, 22, 23, and 24 are the ones that contain the asm code that game runs on. They also contain data that the code uses. They can all be found in the /src/ folder.

-Bank 0 contains the game's main code.  
-Bank 1 has the code used by many menus, such as pause menus, mission select screens, and password entry.  
-Bank 2 handles updating objects (such as enemies and probably Gex).  
-Bank 3 is made up of miscellaneous code and data.  
-Bank a handles loading objects.  
-Bank b contains code related to collectible positions on the map, gex's spawn positions, and most palettes.  
-Banks 21, 22, 23, and 24 handle the audio. The code in these four banks is identical and duplicated. They have different data for the different songs and sound effects.  

## Data banks

All other banks only store certain data. These include sprites, tilesets, map data, blockset data, and collision data. The content stored in these banks is can be found in the /gfx/ and /maps/ folders.
