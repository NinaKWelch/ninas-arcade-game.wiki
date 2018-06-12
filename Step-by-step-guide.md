### 1. Create the Canvas

   For this project the canvas element has already been created in the `engine.js` file. 

   ```
   var doc = global.document,
       canvas = doc.createElement('canvas'),
   ``` 

   To issue drawing commands the canvas needs a context element. This game is drawn in 2D. 

   ```
   var cxt = canvas.getContext('2d'),
   ```

   To see the canvas, set its dimensions and append the canvas to the `index.html` document.

   ```
   canvas.width = 505;
   canvas.height = 606;
   doc.body.appendChild(canvas);
   ```

### 2. Include Images

   The `resources.js` will load all images for the game and cache them for faster loading.

### 3. Game Objects

   The Arcade Game has 3 types of objects
   * Players
   * Enemies
   * Gems (optional)

   The Enemy constructor function has already been created in `app.js`. 
   To start with, it also has one property that renders the enemy image on the canvas.

   NOTE: **This** keyword refers to the Enemy object (functions are first-class objects).
   ```
   var Enemy = function() {
      this.sprite = 'images/enemy-bug.png';
   };
   ```
  To place the enemy on the canvas we need to set its x and y coordinates.
 
  The coordinates start form the top left of the canvas where (x, y) = (0, 0). 

  * if x > 0 the object moves to the right
  * if y > 0 the object moves down the canvas

  These coordinates are the parameters for the Enemy object.

  ```
   var Enemy = function(x, y) {
      this.x = x;
      this.y = y;
      this.sprite = 'images/enemy-bug.png';
   };
   ```

   

   

