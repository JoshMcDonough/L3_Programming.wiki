# Planinng


##  JS Files = 

Player(x, y, w, h, c, xspeed, yspeed)
playerDraw() //playerDraw Function draws player
playerMove() //Player movement Function through the press of space bar
pipeHit(item),
hasPipeHit(pipe), 
hasCollided() //Collision function


Pipe(x,y,w,h,c,xspeed)
pipeDraw() //Function that draws the pipes on the canvas,
pipeMove(){ //Makes the pipes move from the right side of the screen to the left 

## Variables = 

var xPos, 
var pxPos, 
var pyPos, 
var Xspeed, 
var Yspeed, 
var spaceKeyPressed,
var gameRun, 
var settingUp,
var username,
var userNamePass,
var difficulty,
var bird,
var score, 
var realScore, 
var pipes, 
var yRand,
var pipesTotal, 
var pipeCount, 
var pipePairCount, 
var Gap. 
var bg

## CONSTANTS = 

const PLAYER_WIDTH, 
const PLAYER_HEIGHT, 
const SPACE_KEY

## Array = 

pipes.forEach(function(pipe, i)

## Functions = 

function mainLoop() // runs 60times per second basic runs game 

function up() { //Function for the top pipe 
               

function bottom() { //Function for the bottom pipe
                
function scoreCorrect() //This function scoreCorrect halves the score to give real score as score is cacualted by pipes crossing canvas, which is two at time.


function colorRect //ColorRect function to draw the endgame canvas for score and highscore.


function colorText //ColorText function draws the text for score and game over 


function drawBg //DrawBg function draws bg using image for the background


Events =
Keydown // runs keyPressed function  
Keyup // runs keyPressed function 

