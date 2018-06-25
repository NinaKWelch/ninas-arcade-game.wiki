# Get Creative
**Once you have mastered the [basic building blocks](https://github.com/NinaKWelch/ninas-arcade-game/wiki/Step-by-step-guide) of the game it's time to get creative.**

**Figure out what you want the game to do and start with a clean slate & a clear mind!**

***


## Game Logic

### 1. Opening screen
   * Game logo
   * Player character selection 
   * Rules of the game

### 3. Game starts
   * Level 1: Player must collect the key
   * Level 2: Player must collect 3 gems
   * Level 3: Player must collect 6 hearts

### 4. Game ends
   * Display score 
***

## Game in action

The goal of the game for the player is to collect 10 objects: a key, 3 gems and 6 hearts.
The player wins the game as soon as all the 10 objects have been collected.
The player looses the game if he hasn't collected all the objects before he runs out of lives.

The player must avoid bugs. Each time player an a bug collide, the player looses a life and falls back into the starting position.

There are 3 bugs to start with and they increase by 2 on each level of the game. At first the bugs move at a set speed, but as the game progresses, their speed is more random. The changes in speed are triggered by a randomly moving object that is invisible to the player.

This randomly moving object is like a ball that bounces off the canvas 'walls' and gains speed each time it bounces. 

The canvas also has rocks that block the way and the player must move around them. When a bug meets a rock, it changes direction 90% to the right. The rocks also acts as a boundary to the randomly moving object, changing it's direction.

At the start of the game the player has 5 lives and 3 cans of bugspray. Player can use the bugspray to kill bugs before they collide.

At the end of the game, player will get a score based on how many lives and cans of bugspray they have left.
Time could also be a factor.

The player can reset the game anytime they want to.

***

## Level 1

* At the beginning the only collectable object on the screen is the key and it is always at the same position on the top middle block
* 3 rocks are scattered randomly on the canvas
* 3 bugs start moving at set speeds across the canvas from left to right on the pavement blocks
* a random ball is set in motion from the top right of the canvas

## Level 2
* 3 gems are scattered randomly on the canvas
* the rocks are moved randomly to new positions
* 2 bugs get added and start moving set speeds across the canvas from left to right on the grass blocks


* Once the player has collected the key, 3 gems will appear on the canvas in random positions.
* When all the gems have been collected 6 hearts will appear on the canvas in random positions.
* After all the hearts have been collected the player wins the game









Once I figured out how to do the basic game functionality, I wanted to  version of the game, I started thinking 