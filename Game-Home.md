My game: Traffic/Highway game where the player has to avoid traffic and survive as long as possible. 

How you win: The game is endless and based on how long the player lasts.

How you lose: The player touches an enemy object and dies.

How the game functions: Player vehicle controlled by arrow keys. The car can accelerate and decelerate by using the up and down arrow keys.
The aim of the game is to avoid the cars that spawn in four different lanes on the highway.
Score will be counted with an array based on the time the player survives for. Or a death counter.

Code needed:

variables and consts:
playerXpos, playerYpos, PLAYER_SIZE, playerYspeed.
enemyXpos, enemyYpos, enemyYspeed, ENEMY_SIZE.
lineXpos, lineYpos, LINE_SIZE, lineYspeed.

Objects: 
Enemy
Enemy variables // important info for arrays which spawn the enemies later on 


Events:
arrow key movements // makes the player move when pressed
 document.addEventListener('keydown', keyPressed); // runs key controls
            document.addEventListener('keyup', keyReleased); //  runs key controls



functions:
function startPos //tells the player where to start
function mainloop //runs game 60 times per second
playerMove function // moves player
KeyPressed function // key movement 
KeyReleased function //  key movement 

enemyMove function // moves all enemies randomly 
makeEnemy function //  spawns enemies, responsible for random enemy positions when spawning on the canvas
drawEnemy function // draws enemies

colorRect function // draws rectangles

Arrays:
Enemies (holds objects and enemy vars into an array) // spawns the multiple enemies in the game, up to 4 at one time



