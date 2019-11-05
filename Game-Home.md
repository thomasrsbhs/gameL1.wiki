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
lineXpos, lineYpos, LINE_HEIGHT, LINE_WIDTH, lineYspeed.
gameRun == true // runs all functions game plays
gameRun == false // game ends, goes to score screen
totalLines // used to limit total amount of lines
totalEnemies // limits total amount of enemies
score++ // increases the score counter
lineRowCount // limits the number of lines


Objects: 

enemy = {
enemy variables // important info for arrays which spawn the enemies later on.
enemyXpos, enemyYpos, enemyYspeed, ENEMY_SIZE.

line = {  //line info for an array which spawns lines down the canvas the entire game.
line variables:
lineXpos, lineYpos, LINE_HEIGHT, LINE_WIDTH, lineYspeed, LINE_GAP, LINE_H_GAP.

Events:

keyPressed == true // makes the player move when pressed
keyReleased == true // stops the player moving when the key is released
 document.addEventListener('keydown', keyPressed); // runs key controls
            document.addEventListener('keyup', keyReleased); //  runs key controls
difficulty prompt // creates a prompt for the player to enter their chosen difficulty
Username prompt // Creates a prompt for the player to enter their username that will store and display at the end of the 
.toLowercase // converts all text entered to lower case for the difficulty to run, in case of typos



functions:
mainloop //runs game 60 times per second, runs all functions.
function startPos //tells the player where to start, after death.
playerMove function // moves player, uses player vars.
KeyPressed function // key movement registers keys pressed.
KeyReleased function //  key movement registers when key is released.
manageTraffic // manages the position of the enemies so they don't spawn on a line

lineMove function // moves all lines down the canvas (Y down)
makeLine function //  creates the lines in order and runs through the mainloop.
drawLine function  // draws the lines through a colorRect (x,y,w,h,c)

enemyMove function // moves all enemies randomly at different random speeds.
makeEnemy function //  spawns enemies, responsible for random enemy positions when spawning on the canvas.
drawEnemy function // draws enemies, stores info (x,y,w,h,c)

drawImg function // draws images in the canvas
colorRect function // draws rectangles, both the enemies and the player square.
colorText // draws text in the game over screen


Arrays:

Enemies (holds objects and enemy vars into an array) // spawns the multiple enemies in the game, up to 4 at one time in random sequences. 


lines (holds objects for line info into an array) // spawns and places lines in the game. up to 5 positions with many lines. Array duplicates these lines.



