
**Once you have mastered the [basic building blocks](https://github.com/NinaKWelch/ninas-arcade-game/wiki/Step-by-step-guide) of the game it's time to get creative.**

**Figure out what you want the game to do and start with a clean slate & a clear mind!**

***


## Game Logic

### 1. Opening screen
   * Game logo
   * Player character selection 
   * Rules of the game

### 2. Game starts
   * Level 1: Player must collect the key
   * Level 2: Player must collect 3 gems
   * Level 3: Player must collect 6 hearts

### 3. Game ends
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
* 3 rocks are moved randomly to new positions
* 2 bugs get added and start moving set speeds across the canvas from left to right on the grass blocks
* the random ball continues it's motion 

## Level 3

* 6 stars are scattered randomly on the canvas
* 3 rocks are moved randomly to new positions
* 2 bugs get added and start moving set speeds across the canvas from left to right on the top and bottom blocks
* the random ball continues it's motion


***
# Game Development


## 1. Preparation

Create a new repository from the [original files](https://github.com/udacity/frontend-nanodegree-arcade-game) and and open `app.js`. Comment out everything related to the Enemy constructor function, but keep the event listener active.

Next, go to `engine.js` and comment out the following code:

```
    function updateEntities(dt) {
       /*allEnemies.forEach(function(enemy) {
            enemy.update(dt);
        });
        player.update();*/
    }

    ...

    function renderEntities() {
       /*allEnemies.forEach(function(enemy) {
            enemy.render();
        });

        player.render();*/
```
We also need to add all the sprite images used in the game to the `Resources` array in `engine.js`:

```
    Resources.load([
        'images/stone-block.png',
        'images/water-block.png',
        'images/grass-block.png',
        'images/enemy-bug.png',
        'images/char-boy.png',
        'images/char-cat-girl.png',
        'images/char-horn-girl.png',
        'images/char-pink-girl.png',
        'images/char-princess-girl.png',
        'images/selector.png',
        'images/key.png',
        'images/gem-blue.png',
        'images/gem-green.png',
        'images/gem-orange.png',
        'images/heart.png',
        'images/rock.png',
        'images/star.png'
    ]);
```


## 2. Character Selection

To display all the character options on the screen, let's first create a constructor function:

```
// Character selection constructor function
var CharSelector = function(x, y) {
    this.x = x;
    this.y = y;
    this.sprite = 'images/char-boy.png'; // Default character
    this.render = function() {
        ctx.drawImage(Resources.get(this.sprite), this.x, this.y);
    };
};
```
Then the objects for character selector, 5 different characters and the player:

```
// Character selector objects
var selector = new CharSelector(0, 415); // Selector for characters
var charBoy = new CharSelector(0, 407); // 1. character
var charCatGirl = new CharSelector(101, 407); // 2. character
var charHornGirl = new CharSelector(202, 407); // 3. character
var charPinkGirl = new CharSelector(303, 407); // 4. character
var charPrincessGirl = new CharSelector(404, 407); // 5. character
var player = new CharSelector(202, 392); // Player
```

The selector and each character have a different sprite than the constructor, so we need to change it:

```
//Character selector object properties
selector.sprite = 'images/selector.png';
charCatGirl.sprite = 'images/char-cat-girl.png';
charHornGirl.sprite = 'images/char-horn-girl.png';
charPinkGirl.sprite = 'images/char-pink-girl.png';
charPrincessGirl.sprite = 'images/char-princess-girl.png';
``` 

The player sprite has to be chosen, so we do not want to see the player on the opening screen:

```
// Character selector methods
player.render = null; // Do not render the player before character is selected

```

Before we render the characters on the canvas, let's create an array for them:

```
// Array for game characters
var allChar = [charBoy, charCatGirl, charHornGirl, charPinkGirl, charPrincessGirl];
```

Now that we have set up all character selection objects, let's head to `engine.js` and add them to the `renderEntities()` function:

```
    function renderEntities() {
        if (!player.render) {
            selector.render();

            allChar.forEach(function(char) {
                char.render();
            });
        }

```

By adding the `if` statement, we only render the selector and characters array, if the player render method is set to null/undefined. 

***

![](http://res.cloudinary.com/ninaw/image/upload/v1530030526/arcade_game_5_jswwaa.png)

***

Now that all the characters are rendered, we have to set up an `eventListener` for the selector object. To do this, go to `app.js` and add a `handleInput` method for the selector object and a new allowed key for 'enter'.

```
document.addEventListener('keyup', function(e) {
   var allowedKeys = {
      13: 'enter',
      37: 'left',
      38: 'up',
      39: 'right',
      40: 'down'
    };
    selector.handleInput(allowedKeys[e.keyCode]);
    player.handleInput(allowedKeys[e.keyCode]);
});
```

Then add the `handleInput` method to the selector object:

```
// Character selector methods
selector.handleInput = function(keyCode) {
    // Move the selector to choose a character
    if (keyCode === 'enter' && !player.render) {
        selectChar();
    } else if (keyCode === 'left' && this.x > 100) {
        this.x -= 101;
    } else if (keyCode === 'right' && this.x < 404) {
        this.x += 101;
    }
};
```

Because the same keys are used for the player object, it is important to make sure that pressing 'enter' does not change the character once the game has started. 

Now we have all the characters on the canvas and the user can move the selector left and right. Next, we need to create the `startGame()` function that is run when a user presses the 'enter' key.

```
// Start playing the game, when player character has been chosen
function startGame() {

    // Assign the chosen player character
    if (selector.x === 0) {
        player.sprite = 'images/char-boy.png';
    } else if (selector.x === 101) {
        player.sprite = 'images/char-cat-girl.png';
    } else if (selector.x === 202) {
        player.sprite = 'images/char-horn-girl.png';
    } else if (selector.x === 303) {
        player.sprite = 'images/char-pink-girl.png';
    } else if (selector.x === 404) {
        player.sprite = 'images/char-princess-girl.png';
    };

    // Render the player on the canvas
    player.render = function() {
        ctx.drawImage(Resources.get(this.sprite), this.x, this.y);
    };

    levelOne();
};
```

We also need to add the player render method to the `renderEntities()` function:

```
    function renderEntities() {
        if (!player.render) {
            selector.render();

            allChar.forEach(function(char) {
                char.render();
            });
        }

        if (player.render) {
            player.render();
        }
```

There we have it. User can select a player by pressing 'enter' and the game is set.


## 3. Player Movement

At the start of the game the player is positioned on the bottom middle block, but no `handleInput` method has yet been created to move the player. We can add this to the new `startGame()` function.

```
// Start first level of the game (player must collect the key)
function levelOne() {

    // Move the player with keyboard commands
    player.handleInput = function(keyCode) {
        if (keyCode === 'left' && this.x > 100) {
            this.x -= 101;
        } else if (keyCode === 'up' && this.y > 0) {
            this.y -= 83;
        } else if (keyCode === 'right' && this.x < 404) {
            this.x += 101;
        } else if (keyCode === 'down' && this.y < 392) {
            this.y += 83;
        } else if (keyCode === 'enter') {
            resetGame();
        }
    };

    // Update method for the player
    player.update = function() {
    };
};
```

I've also added the `player.update` method here although it's still empty. We can also add a basic `resetGame()` function that returns the player into the starting position.

```
// Reset the game
function resetGame() {
     // Move the player back to the starting position
     player.x = 202;
     player.y = 392;
};
```

***

![](http://res.cloudinary.com/ninaw/image/upload/v1530033615/arcade_game_6_xzjeiq.png)

***


## 4. Collectables

The player will collect 10 objects too win the game. They are one key, 3 gems and 6 hearts.

Lets first create a constructor function for them. Initially it has the coordinates and sprite of the key.

```
// Collectables constructor function
var Collectable = function() {
    this.x = 202;
    this.y = -15;
    this.sprite = 'images/key.png'; // default collectable
    this.render = function() {
        ctx.drawImage(Resources.get(this.sprite), this.x, this.y);
    };   
};
```

Now that we have the constructor function, we can start creating the new objects:

```
// Collectable objects
var key = new Collectable();
var blueGem = new Collectable();
var greenGem = new Collectable();
var orangeGem = new Collectable();
var heart1 = new Collectable();
var heart2 = new Collectable();
var heart3 = new Collectable();
var heart4 = new Collectable();
var heart5 = new Collectable();
var heart6 = new Collectable();
```

Then we'll give them some properties:

```
// Collectable object properties
blueGem.sprite = 'images/gem-blue.png';
greenGem.sprite = 'images/gem-green.png';
orangeGem.sprite = 'images/gem-orange.png';
```

We'll also create arrays for gems, hearts and collected items. The collected items array will be empty to start with.

```
// Array for gems
var allGems = [blueGem, greenGem, orangeGem];
// Array for hearts
var allHearts = [heart1, heart2, heart3, heart4, heart5, heart6];
// Array for collected objects
var allCollected = [];
```


## 5. The key

On level one, player collects the key. The key will always be on the middle water block.

the `levelOne()` function has already been created. All we need to do now, is to add the key to the `renderEntities()` function in `engine.js`.

```
if (player.render) {
    key.render();

    // Player is always last on the render list
    player.render();
}
```
 
Now the key is rendered on the canvas when a player is selected.

***

![](http://res.cloudinary.com/ninaw/image/upload/v1530429948/arcade_game_7_pjzqxc.png)

***


## 5. Collected items

Each time the player collects an item it will be added to the `allCollected[]` array. We will also render each collected item on the top of the canvas in the order they are collected. 

To start setting this up, let's add a function:

```
function addToCollected(collectable) {

    // Add the collectables to allCollected array
    allCollected.push(collectable);

    // Show collectables on the top of the canvas
    collectable.render = function() {
        ctx.drawImage(Resources.get(this.sprite), this.x, -15, 40, 65);
    };
};
```

## 6. Level One - collecting the key

So far, we have set up what happens to the collected items. Now we have to detect when they are collected. 

To do this, let's create `checkCollisions()` function and add our first collision detection statement. 

```
// Check interactions with player and other objects
function checkCollisions() {
    if (allCollected.length === 0 && key.x === player.x && key.y > (player.y - 50) && key.y < (player.y + 50)) {
       // Add the key to collected array
       addToCollected(key);
       levelTwo();
    };
};
```
Now, let's add the `levelTwo()` function that renders the gems on the canvas, when the key is collected.

```
// Start second level of the game
function levelTwo() {
    // Render the gems on the canvas
    allGems.forEach(function(gem) {
        gem.x = Math.floor((Math.random() * 5) + 0) * 101;
        gem.y = Math.floor((Math.random() * 2) + 1) * 83;
    });

    // Position gems on the blocks and move green and orange gems further down
    blueGem.y += 53;
    greenGem.y += 219;
    orangeGem.y += 219;
};
```

Gem coordinates are somewhat random:

- blue gem will be somewhere on the stone blocks
- green and orange gems will be somewhere on the grass blocks

The green and orange gems may end up on the same block. If this happens, we'll have to move them.

```
function checkCollisions() {
    ...

     // Move green and orange gems if they are in the same position
    if (greenGem.y === orangeGem.y && greenGem.x === orangeGem.x) {
        greenGem.x = 0;
        orangeGem.x = 404;
    };
};
```

Lastly, add some changes to `engine.js`:
  
1. Add `checkCollisions()` to the `update(dt)` function so it runs each time the canvas is updated 

```
    function update(dt) {
        updateEntities(dt);
        checkCollisions();
    }
```

2. Add the gems to `renderEntities()` function

```
        if (player.render) {
            key.render();

            if (allCollected[0] === key) {
                allGems.forEach(function(gem) {
                    gem.render();
                });

            };
            ...
        };
```

When all this is set the key will pop to the top when player collects it and the gems will appear.

***

![](http://res.cloudinary.com/ninaw/image/upload/v1530436389/arcade_game_8_wekkpp.png)

***

## 7. Level Two - collecting the gems

On level two, the player collects gems. Let's set up collision detection for them.

```
function checkCollisions() {
    if (allCollected.length > 0 && allCollected.length < 5) {
        for (var i = 0; i < allGems.length; i++) {
            var anyGem = allGems[i];
            var gemIndex = allGems.indexOf(allGems[i]);

            if (anyGem.x === player.x && anyGem.y > (player.y - 50) && anyGem.y < (player.y + 50)) {
                // Move the gem to collected
                addToCollected(anyGem);
                // remove the gem from allGems array
                allGems.splice(gemIndex, 1);
            }
        };
    } else if (allCollected.length === 0 && key.x === player.x && key.y > (player.y - 50) && key.y < (player.y + 50)) {
        // Add the key to collected array
        addToCollected(key);
        // Move to level two
        levelTwo();
    };
}
```

Now the player can collect the gems, but they will not appear at the top of the canvas once collected (although the key does). The happens, because we're using the `allGems` array to render the gems and each time a gem is collected, we remove it form the array. At the same time, we're moving the gems to the `allCollected` array.

So, to make the gems appear on top, we can add the `allCollected` array into `renderEntities()` function:


```
        if (player.render) {
            key.render();

            allCollected.forEach(function(collectable) {
                collectable.render();
            });
            ...
        }
```

Also, let's put all collected items in an orderly row. This is done by multiplying the index of each collected item by 50.

```
function checkCollisions() {
    ...
    // Place each collectable 50px apart in the order they are collected
    // The x coordinate for first collectable is 0 
    for (var i = 0; i < allCollected.length; i++) {
        allCollected[i].x = allCollected.indexOf(allCollected[i]) * 50;
    };
} 
```

Great! Once all the gems are collected let's move to level three.

## 8. Level Three - collecting the hearts

To set up level three, we need to detect, when all gems have been collected. 

Let's start by creating `levelThree()` function.

```
// Start third level of the game (player must collect the hearts)
function levelThree() {

    // Render the hearts on the canvas
    allHearts.forEach(function(heart) {
        heart.x = Math.floor((Math.random() * 5) + 0) * 101;
        heart.y = Math.floor((Math.random() * 1) + 0) * 83;
        heart.sprite = 'images/heart.png';
    });

    // Scatter the hearts on the blocks
    heart3.y += 83;
    heart4.y += 166;
    heart5.y += 332;
    heart6.y += 332;
};
```

Just like the gems, the heart coordinates are somewhat random:

- `heart1` and `heart2` will be on water blocks
- `heart3` and `heart4` will be on stone blocks
- `heart5` and `heart6` will be on grass blocks

Some of them may end up on the same block. If this happens, we'll have to move them.

```
function checkCollisions() {
    ...
    // Move hearts if they are in the same position
    if (heart1.y === heart2.y || heart5.y === heart6.y) {
        heart1.x = 202;
        heart2.x = 404;
        heart5.x = 101;
        heart6.x = 303;
    };
    ...
}
```

At this point, the hearts will not appear on the canvas when all the gems have been collected. To do so, we'll have to call the `levelThree` function from the `addToCollected()` function:

```
function addToCollected(collectable) {

    ...
    // Move to level three when all the gems have been collected
    if (allCollected.length === 4) {
        levelThree();
    };
};
```

Lastly, go to `engine.js` and add the `allHearts` array to `renderEntities` function.

```
        if (player.render) {
            key.render();

            allCollected.forEach(function(collectable) {
                collectable.render();
            });

            if (allCollected.length >= 4) {
                allHearts.forEach(function(heart) {
                    heart.render();
                });
            } else if (allCollected[0] === key) {
                allGems.forEach(function(gem) {
                    gem.render();
                });
            };

            // Player is always last on the render list
            player.render();
        }
```

There we have it, we've reached level three!

***

![](http://res.cloudinary.com/ninaw/image/upload/v1530440986/arcade_game_9_meynis.png)

***


## 9. Winning the game

Now that all the hearts are on the canvas, we'll need to collision detection for them. At this point we can also determine, when the game is won.

Let's start with creating winGame() function.

```
// Player wins the game
function winGame() {
    alert('You won!');
};
```
Then, let's add the collision detection for hearts and check if all of them have been collected
 
```
function checkCollisions() {

    // Check if Player collects the key, gems & hearts
    if (allHearts.length === 0) {
        // Player wins the game
        setTimeout(function() {
            winGame();
        }, 400);
    } else if (allGems.length === 0) {
        for (var i = 0; i < allHearts.length; i++) {
            var anyHeart = allHearts[i];
            var heartIndex = allHearts.indexOf(allHearts[i]);

            if (anyHeart.x === player.x && anyHeart.y > (player.y - 50) && anyHeart.y < (player.y + 50)) {
                // Move the gem to collected
                addToCollected(anyHeart);
                // remove the gem from allGems array
                allHearts.splice(heartIndex, 1);
            }
        };
    } else if (allCollected.length > 0 && allCollected.length < 5) {
        for (var i = 0; i < allGems.length; i++) {
            var anyGem = allGems[i];
            var gemIndex = allGems.indexOf(allGems[i]);

            if (anyGem.x === player.x && anyGem.y > (player.y - 50) && anyGem.y < (player.y + 50)) {
                // Move the gem to collected
                addToCollected(anyGem);
                // remove the gem from allGems array
                allGems.splice(gemIndex, 1);
            }
        };
    } else if (allCollected.length === 0 && key.x === player.x && key.y > (player.y - 50) && key.y < (player.y + 50)) {
        // Add the key to collected array
        addToCollected(key);
        // Move to level two
        levelTwo();
    };
```

All done!

***

![](http://res.cloudinary.com/ninaw/image/upload/v1530442748/arcade_game_10_zz0kam.png)

***

## 10. Scoreboards

Let's create two scoreboards. 

* One at the top, that is a background for the collectables.
* One at the bottom, that shows the level the player is on and how many lives they have left.

To show the lives, we need a variable:

```
var lives = 5; // At the beginning the player has 5 lives
```

Also, lets extend the canvas height in `engine.js`, so we can place the game stats under the game board.

```
    canvas.height = 636;
```

Now we're ready to create a constructor function for the game stats. 

```
// Game stats constructor function
var GameStats = function(x, y) {
    this.x = x;
    this.y = y;
    this.level = 'Level ' + level;
    this.life = 'Lives: ' + lives;
    this.render = function() {
        // Background color
        ctx.fillStyle = 'rgba(255, 255, 255, 1)';
        // Content box
        ctx.fillRect(this.x, this.y, 505, 50);
        // Font size and style
        ctx.font = '18px Verdana';
        // Font color
        ctx.fillStyle = '#333';
        // Level
        ctx.fillText(this.level, this.x, (this.y + 20), 130);
        // Lives
        ctx.fillText(this.life, (this.x + 440), (this.y + 20), 60);
    };
};
```

And then the objects and properties

```
// Game stats objects
var statsCollectables = new GameStats(0, 0); // Popup window
var statsLevelOne = new GameStats(0, 586); // Level one stats
var statsLevelTwo = new GameStats(0, 586); // Level two stats
var statsLevelThree = new GameStats(0, 586); // Level three stats

// Game stats object properties
statsCollectables.level = ''; // no text
statsCollectables.life = ''; // no text
statsLevelTwo.level = 'Level 2';
statsLevelThree.level = 'Level 3';
```

Finally, lets add the game stats objects to the `renderEntities()` function in `engine.js`.

```
function renderEntities() {
    ...
        if (player.render) {
            // Player launching pad
            star.render();

            // Enemies
            allEnemies.forEach(function(enemy) {
                enemy.render();
            });

            // Background for collectables
            statsCollectables.render();

            // Collectables
            allCollected.forEach(function(collectable) {
                collectable.render();
            });

            // Render each level based on what has been collected
            if (allCollected.length >= 4) {
                // Instructions for level three
                statsLevelThree.render();

                // Hearts foe level three
                allHearts.forEach(function(heart) {
                    heart.render();
                });
            } else if (allCollected[0] === key) {
                // Instructions for level two
                statsLevelTwo.render();

                // Gems for level two
                allGems.forEach(function(gem) {
                    gem.render();
                });
            } else if (allCollected.length === 0) {
                // Instructions for level one
                statsLevelOne.render();

                // Key for level one
                key.render();

                // Rocks for level one
                allRocks.forEach(function(rock) {
                    rock.render();
                });
            };
```

## 11. Pop-ups

The popups for different game states are:

1. 'How to play' instructions
2. 'Choose a player' instructions
2. 'How to move player' instructions
3. 'No more lives' if player looses
4. 'Congratulations' if player wins

We can create these using HTML and CSS. Open `index.html` and add some divs with the content.

```
<body>
	<div id="gameHowToPlayPopup" class="popup">
		<h3>How to Play</h3>
		<p>This game has three levels. Each level has items you need to collect.</p>
		<p>You can't pass through rocks and you must avoid the bugs!</p>
		<p>Things may move around randomly :)</p>
		<button class="select-btn">Start Game</button>
	</div>

	<div id="gameCharPopup" class="popup">
		<h3>Choose a Player</h3>
		<p>Use right <span class="controls">&#x25ba</span> and left <span class="controls">&#x25c4</span> arrow keys to select</p>
		<p>Tap <span class="controls">Enter</span> to choose</p>
	</div>

	<div id="gameStartPopup" class="popup-top">
		<p>Move player with <span class="controls">&#x25c4</span> <span class="controls">&#x25b2</span> <span class="controls">&#x25bc</span> and <span class="controls">&#x25ba</span> keys</p>
	</div>

	<div id="gameEndPopup" class="popup">
		<h3>No More Lives!</h3>
		<p>And you still have items to collect :(</p>
		<button class="reset-btn">Start Again</button> <button class="select-btn">Change Player</button>
	</div>

	<div id="gameWinPopup" class="popup">
		<h3>Gongrats, you won!</h3>
		<p>Want to have another go?</p>
		<button class="reset-btn">Play Again</button> <button class="select-btn">Change Player</button>
	</div>
    ...
</body>
```

Then we will need to make some changes to the `body` styles. We'll also add styling for the `popup` classes, that will have a heading, paragraph, a button and some unicode within a `span` tag. Paragraph styling is included in the `body` class.

Only the `gameHowToPlayPopup` is visible at the outset.

```
body {
	width: 505px;
	margin: 0 auto;
    margin-top: 25px;
    text-align: center;
	font-family: Verdana, sans-serif;
    font-size: 16px;
    color: #666;

}

.popup,
.popup-top {
	position: absolute;
	box-sizing: border-box;
	width: 365px;
	border: 1px solid green;
	border-radius: 10px;
	box-shadow: 5px 5px 10px #999;
	background-color: rgba(255, 255, 255, 0.9);
}

.popup {
	margin: 118px 70px;
	padding: 20px 10px;
}

.popup-top {
	margin: -15px 70px;
	padding: 0 10px;
}

.popup h3 {
	color: green;
}

.controls {
	border: 1px solid green;
	border-radius: 5px;
	padding: 0 3px;
}

.reset-btn,
.select-btn {
	background-color: green;
	border: 1px solid light green;
	border-radius: 10px;
	box-shadow: 5px 5px 10px #999;
	padding: 12px;
	font-size: inherit;
	font-weight: bold;
	color: #fdfdfd;
}

#gameCharPopup,
#gameStartPopup,
#gameEndPopup,
#gameWinPopup {
	display: none;
}
```

There are two type of buttons in the popups. One for starting a new game and another for selecting a new character. Let's create arrays for these buttons in `app.js`

```
const resetButton = [...document.querySelectorAll('.reset-btn')]; //array of 'restart game' buttons
const selectButton = [...document.querySelectorAll('.select-btn')]; //array of 'select character' buttons
```

Now we can create event listeners for when these buttons are clicked. 

```
//event listener for start game buttons
resetButton.forEach(function(button) {
    button.addEventListener('click', resetGame);
});

//event listener for select character buttons
selectButton.forEach(function(button) {
    button.addEventListener('click', selectChar);
});

```
The 'selectChar()` function has not yet been created, but before that, let's create the variables for the popups:

```
const howToPlayPopup = document.getElementById('gameHowToPlayPopup');
const selectCharPopup = document.getElementById('gameCharPopup');
const startGamePopup = document.getElementById('gameStartPopup');
const endGamePopup = document.getElementById('gameEndPopup');
const winGamePopup = document.getElementById('gameWinPopup');
```

Now we can create the `selectChar()` function that will run before all other functions. 

If this is the first game and the player clicks on the `start game` button in `how to play` popup, the instructions will be removed and `choose a character` popup will be shown. 

If this is a repeat game and the player wants to choose another character, the `selectChar` function will first remove the current player. Once the current player is removed the `renderEntities()` function in `engine.js` will take effect, and character selection will be shown.

```
// Select the player character
function selectChar() {

    // Remove the current player character, if 'change player' button has been clicked
    player.render = null;

    // Remove 'how to play' instructions, if 'start game' button has been clicked
    howToPlayPopup.style.display = 'none';

    // Show 'select a player' instructions
    selectCharPopup.style.display = 'initial';

};
```

We also need to remove `how to play` popup if player chooses a character instead of clicking on the `Start Game` button. This can be done within the startGame() function.

```
function startGame() {
    howToPlayPopup.style.display = 'none';
    ...
}
```

Once the character has been selected and the player is on the first level of the game, we want to remove `choose a player` popup and show instructions on how to move the player. This instructions popup will only show for 3 seconds.

```
function levelOne() {

    // Remove 'select a player' instructions
    selectCharPopup.style.display = 'none';

    // Show 'start the game' instructions
    startGamePopup.style.display = 'initial';

    // Close 'start the game' instructions after 3 sec
    setTimeout(function() {
        startGamePopup.style.display = 'none';
    }, 3000);
    ...
}
```

Finally, let's remove the alerts and add `You won` and `No More Lives` popups to `winGame()` and `endGame()` functions.

```
// Player wins the game
function winGame() {
    // Show 'You won' popup
    document.getElementById('gameWinPopup').setAttribute('style', 'display: initial;');
};

// End the game
function endGame() {
    // Show 'No lives' popup
    document.getElementById('gameEndPopup').setAttribute('style', 'display: initial;');
};
```

This is how the popups will look.

***
![](http://res.cloudinary.com/ninaw/image/upload/c_scale,w_280/v1532878792/arcade_game_13_elr42t.png)
![](http://res.cloudinary.com/ninaw/image/upload/c_scale,w_280/v1532878796/arcade_game_14_yrpgqv.png)
![](http://res.cloudinary.com/ninaw/image/upload/c_scale,w_280/v1532878794/arcade_game_15_qg4kf0.png)
![](http://res.cloudinary.com/ninaw/image/upload/c_scale,w_280/v1532878791/arcade_game_16_bsp9cj.png)
***

## 12. Enemies

Now that we know what the player has to do to win the game, let's make it harder to win by introducing some enemies. 

First, let's add enemy constructor function:

```
// Enemy constructor function
var Enemy = function(x, y) {
    this.x = x;
    this.y = y;
    // randomised speed for each of the enemy objects
    this.speed = Math.floor((Math.random() * 1000) + 1);
    // The image/sprite for enemies (uses a helper to easily load images)
    this.sprite = 'images/enemy-bug.png';
    this.update = function(dt) {
        // Update the enemy's position
        // multiply any movement by the dt parameter (a time delta between ticks)
        // (ensures the game runs at the same speed for all computers)
        this.x += this.speed * dt;
    }
    this.render = function() {
        ctx.drawImage(Resources.get(this.sprite), this.x, this.y);
    };
};
```

Then the enemy objects:

```
// Enemy objects
var enemy1 = new Enemy(-100, 60);
var enemy2 = new Enemy(-100, 143);
var enemy3 = new Enemy(-100, 226);

```

And the `allEnemies` array:

```
// Array for enemies
var allEnemies = [enemy1, enemy2, enemy3];

```

Next, go to `engine.js` and add the `allEnemies` array to `updateEntities(dt)` and `renderEntities()` functions.

```
    function updateEntities(dt) {
        if (player.render) {
            player.update();

            allEnemies.forEach(function(enemy) {
                enemy.update(dt);
            });
        }
    }

    function renderEntities() {
        ...
        if (player.render) {
            key.render();
            star.render();

            allEnemies.forEach(function(enemy) {
                enemy.render();
            });
        ...
    }
```

At the moment the enemies only move in and out of the canvas. To loop the movement, add this code to `checkCollisions()`:

```
function checkCollisions() {
    ...
    // Keep enemy moving across the canvas
    for (var i = 0; i < allEnemies.length; i++) {
        if (allEnemies[i].x > 505) {
            allEnemies[i].x = -100;
        }
    };
}
```

***

![](http://res.cloudinary.com/ninaw/image/upload/v1530445403/arcade_game_11_viipcw.png)

***


## Lives

The player has 5 lives. Each time player collides with a bug, they loose a life and move back to the starting point. 

First, we need a variable for lives with a value of 5.

```
var lives = 5;

```
