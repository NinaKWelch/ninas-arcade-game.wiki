## 1. Game Canvas

   The [canvas element](https://developer.mozilla.org/en-US/docs/Web/API/CanvasRenderingContext2D/canvas) for this project has already been created in the `engine.js` file. 

   ```
   var doc = global.document,
       canvas = doc.createElement('canvas'),
   ``` 

   To issue drawing commands the canvas needs a [context element](https://developer.mozilla.org/en-US/docs/Web/API/CanvasRenderingContext2D). This game is drawn in 2D. 

   ```
   var cxt = canvas.getContext('2d'),
   ```

   The [width](https://developer.mozilla.org/en-US/docs/Web/API/HTMLCanvasElement/width) and [height](https://developer.mozilla.org/en-US/docs/Web/API/HTMLCanvasElement/height) properties have also been set and the canvas has been appended to the `index.html` document.

   ```
   canvas.width = 505;
   canvas.height = 606;
   doc.body.appendChild(canvas);
   ```

## 2. Game Images

   The `resources.js` will load all images for the game and cache them for faster loading.

   All images have the same dimensions (101 x 171). 

   The canvas is divided into 6 rows and 5 columns (see `render()` function in `engine.js`). Row height is 83px and column width 101px.
  
   Note that each image block (water, stones & grass) has a transparent top margin of about 50px, so the top left corner of canvas is actually 50px above the visible blocks. This is important to know when we start positioning and moving the game objects on the canvas. 


## 3. Game Objects

   The Arcade Game has 2 or 3 types of [objects](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object):
   * Enemies
   * Player(s)
   * Gems (optional)

   ### The Enemy Object
   The Enemy [constructor function](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/constructor) has already been created in `app.js`. 
   To start with, it also has one **property**.

   NOTE: **This** keyword refers to the Enemy constructor function (functions are first-class objects).

   ```
   var Enemy = function() {
      this.sprite = 'images/enemy-bug.png';
   };
   ```
  
   We also have a [render method](https://developer.mozilla.org/en-US/docs/Web/API/CanvasRenderingContext2D) for the Enemy Object.

   ```
   // Draw the enemy on the screen, required method for game
   Enemy.prototype.render = function() {
      ctx.drawImage(Resources.get(this.sprite), this.x, this.y);
   };
   ```

 The `ctx.drawImage` is asking for 3 parameters: 
1. `Resources.get(this.sprite)` - the image to draw
2. `this.x` - the x coordinate for the image
3. `this.y` - the y coordinate for the image 

   So, to place the enemy on the canvas we need to set its **x** and **y** coordinates.

   The [canvas coordinate space](https://developer.mozilla.org/en-US/docs/Web/API/Canvas_API/Tutorial/Drawing_shapes) start form the top left of the canvas where (x, y) = (0, 0).

  * if x > 0 the object moves to the right
  * if y > 0 the object moves down the canvas

  We can also set these coordinates as [parameters](https://www.w3schools.com/js/js_function_parameters.asp) for the Enemy constructor function, so that each new enemy object we create, can have it's own coordinates.

  ```
   var Enemy = function(x, y) {
      this.x = x;
      this.y = y;
      this.sprite = 'images/enemy-bug.png';
   };
   ```
   
   Now we are ready to instantiate more enemy objects using the [new operator](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/new). 
  
  To calculate the enemy1's **y** coordinate we can try to match its bottom left corner with the bottom left corner of the first stone block from the top. The enemy image has about 15px transparent bottom margin so we have to take that into account. 
   
   (50 + 83 + 83) - (171 - 15) = 60

  The next enemy will be 83px lower etc.

   ```
   // Now instantiate your objects.
   var enemy1 = new Enemy(0, 60);
   var enemy2 = new Enemy(0, 143);
   var enemy3 = new Enemy(0, 226);

   ```
   
   Next, we are asked to place all enemy objects in an [array](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array) called `allEnemies`. 
   This is so that `renderEntities()` function can render all the enemy objects on the canvas (see `engine.js`). 

   ```
   // Place all enemy objects in an array called allEnemies
   var allEnemies = [enemy1, enemy2, enemy3];
   ```
 
   ### The Player Object
   Now that we know how the Enemy constructor function was created, we can create one for the Player too.

   ```
   // Now write your own player class
   var Player = function(x, y) {
      this.x = x;
      this.y = y;
      this.sprite = 'images/char-boy.png';
   };
   ```

   Just like the Enemy object, the Player object requires an `update()` and `render()` method to create the [game loop](https://developer.mozilla.org/en-US/docs/Games/Anatomy).

   ```
   // This class requires an update() and render() method.
   var Player = function(x, y) {
      this.x = x;
      this.y = y;
      this.sprite = 'images/char-boy.png';
      this.update = function() {
         // code
      };
      this.render = function() {
         ctx.drawImage(Resources.get(this.sprite), this.x, this.y);
      };
   };
   ```
   
   This is our Player constructor function and we can use it to instantiate our Player object using the [new operator](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/new).

   ```
   // Place the player object in a variable called player
   var player = new Player(202, 392);
   ```
   
***

   At this point, your screen should look like this, when you open the `index.html` on your browser:

   ![](http://res.cloudinary.com/ninaw/image/upload/v1529068637/arcade_game_1_t4h1qv.png)

***

## 4. Game Loop

   In this game, the movement of the player is controlled by keyboard keys and the enemies move form left to right at random speeds. The player wins the game by reaching to the top or looses a life, if he collides with the enemy. 

   ### Player Input

   We have already been given the [event listener](https://developer.mozilla.org/en-US/docs/Web/API/EventListener) for the **up**, **down**, **left** and **right** keys in the `app.js`.

   ```
   // This listens for key presses and sends the keys to your
   // Player.handleInput() method. You don't need to modify this.
   document.addEventListener('keyup', function(e) {
      var allowedKeys = {
         37: 'left',
         38: 'up',
         39: 'right',
         40: 'down'
      };

      player.handleInput(allowedKeys[e.keyCode]);
   });
   ```

   Next, we have to add the `handleInput()` method to our player object, so that when we press the keys, the player will move accordingly. We will use the `keyCode` as our [argument](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Functions/arguments). 

  It is also important to remember, that the player should not step outside of the canvas.

   ```
   // This class requires a handleInput() method.
   var Player = function(x, y) {
      ...
       this.handleInput = function(keyCode) {
          if(keyCode === 'left' && player.x > 100) {
             player.x -=100;
          } else if(keyCode === 'up' && player.y > 0) {
             player.y -=83;
          } else if(keyCode === 'right' && player.x < 404) {
             player.x +=100
          } else if(keyCode === 'down' && player.y < 392) {
             player.y += 83;
          }
       }
   };
   ```

  ### Enemy Speed

  To make the enemies move across the canvas at different speeds, the `Enemy.prototype.update()` method needs to update each enemy position differently. This can be done by increasing the value of **x** (x moves the object from left to right) by a random number. 

   First, add a speed property to the Enemy object using [`Math.random()`](https://www.w3schools.com/Jsref/jsref_random.asp).

   ```
   var Enemy = function(x, y) {
      this.x = x;
      this.y = y;
      this.speed = Math.floor((Math.random() * 1000) + 1);
      this.sprite = 'images/enemy-bug.png';
   };
   ``` 

   Then add a new value to `this.x` in the `Enemy.prototype.update()` method. For consistency, we are also asked to multiply any movement by the `dt` parameter (a [time delta](https://en.wikipedia.org/wiki/Delta_timing) between ticks) defined by the `main()` loop in `engine.js`. 

   We also have to create a 'loop' for the enemies, so that they move in and out of the canvas in a continuous cycle. 

   ```
   // Update the enemy's position
   // Parameter: dt, a time delta between ticks
   Enemy.prototype.update = function(dt) {
      // You should multiply any movement by the dt parameter
      // which will ensure the game runs at the same speed for
      // all computers.
      this.x += this.speed * dt;
      // keep enemy moving across the canvas
      if(this.x > 505) {
         this.x = -100;
      }
   };
   ```

   Now is also a good time to change the starting positions of the enemy objects outside of the canvas.

   ```
   // Instantiate the objects
   var enemy1 = new Enemy(-100, 60);
   var enemy2 = new Enemy(-100, 143);
   var enemy3 = new Enemy(-100, 226);
   ```

***

Now, both the player and enemies are moving.

![](http://res.cloudinary.com/ninaw/image/upload/v1529068635/arcade_game_2_nyplsk.png)

***


   ### Collision detection

   Each time the game loop updates the canvas, everything is redrawn. If the player position is the same as one of the enemies, there is a collision and the player looses a life. 

   Collision detection could be added to the entities themselves or in a separate `checkCollisions()` function as explainend in the `engine.js` file.

   ```
   /* This function is called by main (our game loop) and itself calls all
   * of the functions which may need to update entity's data. Based on how
   * you implement your collision detection (when two entities occupy the
   * same space, for instance when your character should die), you may find
   * the need to add an additional function call here. For now, we've left
   * it commented out - you may or may not want to implement this
   * functionality this way (you could just implement collision detection
   * on the entities themselves within your app.js file).
   */
   function update(dt) {
      updateEntities(dt);
      // checkCollisions();
   }
   ```

   First, create the `checkCollisions()` function in the `app.js`.

   ```
   // Check if the player and an enemy collide before player reaches the top
   function checkCollisions() {
      // loop enemies array
      for(var i = 0; i < allEnemies.length; i++) {
         var enemy = allEnemies[i];

         if(enemy.y === player.y && enemy.x > (player.x - 50) && enemy.x < (player.x + 50)) {
            // end game if the player and enemy positions collide
            alert('Game over!');
         } else if(player.y < 0) {
            /// end game if the player reaches the top without colliding
            setTimeout(function() {
                alert('You won!'); // sets a short delay so that player can reach the top tile
            }, 200);
         }
      }
   }

   ```

   Next, activate the `checkCollisions();` in `engine.js`.

   ```
   function update(dt) {
      updateEntities(dt);
      checkCollisions();
   }
   ```

***

This is how the game ends, if the player and an enemy collide.

![](http://res.cloudinary.com/ninaw/image/upload/v1529068634/arcade_game_3_yxbu7i.png)

***

## 5. Adding lives

   In most games the player can try reaching the goal a few times before the game ends. 
   To do this, we can add a new variable and give it a value that represents maximum number of new tries. 

   ```
   // Variables
   var lives = 5;
   ```
   Then we need to add a function that resets the canvas as long as there are lives left. 

   ```
   function replay() {
      //starting position for player
      player.x = 202;
      player.y = 392;

      //starting position for enemies
      enemy1.x = -100;
      enemy1.y = 60;
      enemy2.x = -100;
      enemy2.y = 143;
      enemy3.x = -100;
      enemy3.y = 226;
   }

   
   ```
 
   Next, we need to add this new functionality to the `checkCollisions()` function.


   ```
   // Check if the player and an enemy collide before player reaches the top
   function checkCollisions() {
      // loop enemies array
      for(var i = 0; i < allEnemies.length; i++) {
         var enemy = allEnemies[i];

         // check if the player and an enemy collide
         if(enemy.y === player.y && enemy.x > (player.x - 50) && enemy.x < (player.x + 50)) {

            // reduce lives
            lives--;

            // end game if there are no more lives left
            if(!lives) {
                alert('Game over!');
            } else {
                // reset the game
                startOver();
            }
         } else if(player.y < 0) {
            // end game if the player reaches the top without colliding
            setTimeout(function() {
                alert('You won!'); // sets a short delay so that player can reach the top tile
            }, 200);
         }
      }
   }
   ```

## 6. Adding Gems

   To make the game more interesting the player can collect gems. Gems will be scattered randomly on the canvas.

   First, we need to load the image files for gems to the **Resources array** in `engine.js`.

   ```
   /* Go ahead and load all of the images we know we're going to need to
   * draw our game level. Then set init as the callback method, so that when
   * all of these images are properly loaded our game will start.
   */
   Resources.load([
      'images/stone-block.png',
      'images/water-block.png',
      'images/grass-block.png',
      'images/enemy-bug.png',
      'images/char-boy.png',
      'images/gem-blue.png',
      'images/gem-green.png',
      'images/gem-orange.png'
   ]);
   ```

   To draw gems on the canvas, we need a constructor function with a render method.

   ```
   // Gem constructor function
   var Gem = function() {
      // Select a random column
      this.x = Math.floor((Math.random() * 5) + 0) * 101;

      // Select a random row (minus 31 to position the gem sprite on the tile)
      this.y = Math.floor((Math.random() * 6) + 0) * 83 - 31;

      // Move gems to the left if it is randomly placed over the player's starting position
      if(this.x === 202 && this.y === 384) {
         this.x = 101;
      };

      this.sprite = 'images/gem-green.png'; // Default image for gems

      // Render method to draw the gems on the canvas
      this.render = function() {
         ctx.drawImage(Resources.get(this.sprite), this.x, this.y);
      };
   };

   ```

   Now we can add more gem objects and create an array for them.

   ```
   // Gems
   var greenGem = new Gem();
   var blueGem = new Gem();
   var orangeGem = new Gem();

   blueGem.sprite = 'images/gem-blue.png';
   orangeGem.sprite = 'images/gem-orange.png';

   // Gems array
   var allGems = [greenGem, blueGem, orangeGem];
   ```
   
   Lastly, we add the gems array to `renderEntities()` function in `engine.js`.

   ```
   /* This function is called by the render function and is called on each game
   * tick. Its purpose is to then call the render functions you have defined
   * on your enemy and player entities within app.js
   */
   function renderEntities() {
      /* Loop through all of the objects within the allEnemies array and call
      * the render function you have defined.
      */
      allEnemies.forEach(function(enemy) {
         enemy.render();
      });

      player.render();

      allGems.forEach(function(gem) {
         gem.render();
      });
   }
   ```
 
   Now we have some gems on the canvas!

***

![](http://res.cloudinary.com/ninaw/image/upload/v1529524155/arcade_game_4_lrwjjd.png)

***

   Next, we need to decide what happens when player collects a gem. 

   In this game each gems has a different value. The value is counted in tokens and player will be able to buy additional lives with the tokens they have. 

   First, let's add a div to `index.html` that displays how many lives are left and how many tokens the player has collected.

   ```
   <body>
      <div class="score">
         Lives: <span class="lives">5</span><br>
	 Tokens: <span class="tokens">0</span>
      </div>
      <script src="js/resources.js"></script>
      <script src="js/app.js"></script>
      <script src="js/engine.js"></script>
   </body>
   ```

   Then we can add variables that we can call to change the starter values.

   ```
   // Variables
   var lives = 5;
   var tokens = 0;

   var showLives = document.querySelector('.lives');
   var showTokens = document.querySelector('.tokens');
   ```
   
   Now we are ready to write the code that will check, if the player has collected a gem. This can be added to the `checkCollisions()` function. We also need to change the token counter to match the lives.

   ```
   // Check if the player and an enemy collide or if palyer has collected a gem
   function checkCollisions() {
      // Loop enemies array
      for(var i = 0; i < allEnemies.length; i++) {
         var enemy = allEnemies[i];

         // check if the player and an enemy collide
         if(enemy.y === player.y && enemy.x > (player.x - 50) && enemy.x < (player.x + 50)) {

            // reduce lives
            lives--;
            showLives.textContent = lives;

            // end game if there are no more lives left
            if(!lives) {
                alert('Game over!');
            } else {
                // reset the game
                startOver();
            }
         } else if(player.y < 0) {
            // end game if the player reaches the top without colliding
            setTimeout(function() {
                alert('You won!'); // sets a short delay so that player can reach the top tile
            }, 200);
         }
      }
      // Loop gems array
      for(var i = 0; i < allGems.length; i++) {
         var gem = allGems[i];

         // check if the player picks up a gem
         if(gem.x === player.x  && gem.y > (player.y - 50) && gem.y < (player.y + 50)) {
            // Add tokens based on gem type
            if(gem.sprite === 'images/gem-green.png') {
               tokens += 500;
            } else if(gem.sprite === 'images/gem-blue.png') {
               tokens += 250;
            } else if(gem.sprite === 'images/gem-orange.png') {
               tokens += 100;
            }

            // Show the new score and remove the gem form the canvas
            showTokens.textContent = tokens;
            gem.x = undefined;
         };
      }
   }
   ```

***

These are the basics for the Arcade Game without any frills.