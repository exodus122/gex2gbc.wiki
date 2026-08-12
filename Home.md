Gex: Enter the Gecko is a 1024kb rom, so it is made up of 64 (0x40) memory banks of size 16kb. The 64 banks are labeled 0x0 through 0x3f. A list of the files contained in each bank can be found at "/src/game.asm". There is a visual representation of the contents of each bank at "/tools/rom2png/gex2.png".

## Code banks

Banks 0, 1, 2, 4, A, B, 21, 22, 23, and 24 are the ones that contain the asm code that game runs on. They also contain data that the code uses. They can all be found in the /src/ folder.

-Bank 0 contains the game's main code.  
-Bank 1 has the code used by menus.  
-Bank 2 handles updating entities (such as enemies and Gex).  
-Bank 3 is made up of graphics and collision code.  
-Bank A contains lists of entities to load in each map.  
-Bank B contains code related to collectible positions on the map, gex's spawn positions, and most palettes.  
-Banks 21, 22, 23, and 24 handle the audio. The code in these four banks is identical and duplicated. They have different data for the different songs and sound effects.  

## Data banks

All other banks only store data. These include sprites, tilesets, blockmaps, blocksets, and collision data. The content stored in these banks is can be found in the /src/gfx/ and /src/data/ folders.
