### 1. Create the canvas

   For this project the canvas element has already been created in the `engine.js` file. 

   ```
   var canvas = doc.createElement('canvas')
   ``` 

   To issue drawing commands the canvas needs a context element. This game is drawn in 2D. 

   ```
   var cxt = canvas.getContext('2d')
   ```

   To see the canvas, it's dimensions have to be set.

   ```
   canvas.width = 505;
   canvas.height = 606;
   ```

