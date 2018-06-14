## Canvas Element

The `<canvas>` element creates a fixed-size blank drawing surface that exposes one or more rendering contexts. To display something, a script first needs to access the rendering context and draw on it. 

The `<canvas>` element has a method called `getContext()`, used to obtain the rendering context and its drawing functions. getContext() takes one parameter, the type of context. 

```
const canvas = document.createElement('canvas'),
const context = canvas.getContext('2d')
```
Link: [MDN Basic usage of canvas](https://developer.mozilla.org/en-US/docs/Web/API/Canvas_API/Tutorial/Basic_usage)

## Constructor Functions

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

## Game Loop

The goal of every game is to present the user(s) with a situation, accept their input, interpret those signals into actions, and calculate a new situation resulting from those acts. Games are constantly looping through these stages, over and over, until some end condition occurs (such as winning, losing, or exiting to go to bed). 


Links:
[Anatomy of a video game](https://developer.mozilla.org/en-US/docs/Games/Anatomy)
