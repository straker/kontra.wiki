**The wiki has been deprecated. Please refer to the [online docs](https://straker.github.io/kontra/) for all Kontra resources.**

The heart of any game. `kontra.gameLoop` requires two functions, `update(dt)` and `render()`. Use `update(dt)` for all your game logic and `render()` to draw the game.

When you are ready, call `start()` to start the game loop. 

```js
var sprite = {
  x: 100,
  y: 100,
  dx: 10,
  width: 10,
  height: 10,
  color: 'red'
};

var loop = kontra.gameLoop({
  // update the game
  update: function(dt) {
    sprite.x += sprite.dx;
  },
  // draw the game
  render: function() {
    kontra.context.clearRect(0 , 0, kontra.canvas.width, kontra.canvas.height);

    kontra.context.fillStyle = sprite.color;
    kontra.context.fillRect(sprite.x, sprite.y, sprite.width, sprite.height);
  },
  // don't auto clear the canvas every frame
  clearCanvas: false
});

// start the game loop
loop.start();
```

## Pausing the Game

If you need to stop or pause the game, just call `stop()`. Use `start()` to start it back up.

```js
// pause the game
loop.stop();

// unpause the game
loop.start();
```

## Changing the game speed

You can pass `fps` to the game loop to set a different game speed (useful for debugging animations).

```js
var loop = kontra.gameLoop({
  update: function() {},
  render: function() {},
  fps: 30  // run the game at 30fps
});
```