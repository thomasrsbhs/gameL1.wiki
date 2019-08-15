My game: Traffic/Highway game where the player has to avoid traffic and survive as long as possible. Mad Max themed 

How you win: The player reaches the end of the highway. Or reaches a timer/score limit. Could be endless/survival

How you lose: The player hits an object on the highway and dies.

How the game functions: Player vehicle controlled by arrow keys. The car can accelerate and decelerate by using the up and down arrow keys.
The aim of the game is to avoid the cars that spawn in four different lanes on the highway.
Score will be counted with an array based on the time the player survives for. 

Code needed:
An array for the cars that randomly spawn on the highway. Need to make sure that there is always a way for the player to advance. So, there must always be a lane free without a car. So, make a random spawn array that makes the cars spawn in each lane in a fair way for the player. A function that contains the cars in the width and height of the highway's length and width and so they spawn contained in the lines.

function mainloop to store all variables

function for player and obstacle collision that kills the player

loop array that spawns, draws and places obstacle into the four lanes.


Car movement speed can vary so that the player can't just ease through the whole thing. 

An array that spawns lines for the road lanes. The cars will need to spawn and stay in these lanes, only the player can change lanes. 

player movement functions to control how fast you can move in x and y directions . Create player speed variables and a function for when key pressed, so the player can move. The car will need to have a default movement speed so the car will always be moving forward unless the back arrow is pressed. This base value would change with difficulty levels.

The player car will need to be a block, will need a color-rect function. The block will be replaced with a car sprite once the game is functional.
Color rect will also be needed for the background of the game eg. road, grass etc  
 

Create difficulty options for the game, eg 'easy', 'medium' and 'hard'  changing speed of the player or the rate at which vehicles and obstacles spawn.
eg easy selected = gamespeed: 50%; 
hard selected = gamespeed: 80%; 




