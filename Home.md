Use the wiki to find out more information about how to use Kontra.js.

## How to use

First things first, you'll want to call `kontra.int(canvas)` which will set up `kontra.context`. You can pass it the ID of the main canvas, or even a canvas object. If you call it without parameters it will just use the first canvas it can find.

All Kontra objects will reference `kontra.context` for rendering, but most can be overridden to reference a different context.

After that, you can create a basic game loop using [[kontra.gameLoop|GameLoop]], set up some [[sprites|Sprite]], and in 20 lines of code have something up and running.

```js
kontra.init();

var sprite = kontra.sprite({
  x: 100,
  y: 100,
  dx: 2,
  color: 'red',
  width: 20,
  height: 40
});
var loop = kontra.gameLoop({
  update: function() {
    sprite.update();
  },
  render: function() {
    kontra.context.clearRect(0 , 0, kontra.canvas.width, kontra.canvas.height);
    sprite.render();
  }
});
loop.start();
```