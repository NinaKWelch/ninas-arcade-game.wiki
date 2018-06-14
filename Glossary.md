


## Constructor functions

Constructors are like regular functions, but we use them with the `new` keyword. If we accidentally forget `new` we will be modifying the global object instead of the newly created object.

A constructor is useful when you want to create multiple similar objects with the same properties and methods. It’s a convention to capitalise the name of constructors to distinguish them from regular functions.

```
const Player = function(x, y) {
   this.x = x;
   this.y = y;
}

const player1 = new Player(200, 400);
```
Link: [Understanding JavaScript Constructors](https://css-tricks.com/understanding-javascript-constructors/)