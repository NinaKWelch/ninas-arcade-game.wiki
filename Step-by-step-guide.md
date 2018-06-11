### 1. Create the Canvas

   For this project the canvas element has already been created in the `engine.js` file. 

   ```
   var doc = global.document,
   var canvas = doc.createElement('canvas'),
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

   


