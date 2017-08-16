**The wiki has been deprecated. Please refer to the [online docs](https://straker.github.io/kontra/) for all Kontra resources.**

`kontra.animation` is an object for drawing sprite sheet animations.

When you create an animation, you must pass it an object that defines the image to use for the animation as well as the width and height of each frame. You must also pass it a list of frames for the animation and frame rate (fps).

*See [[sprite sheet|SpriteSheet]] for more information on creating sprite sheets.*

```js
var spriteSheet = kontra.spriteSheet({
  // ...
});

var animation = kontra.animation({
  spriteSheet: spriteSheet,
  frames: [1,2,3,6],
  frameRate: 10
});
```

Use `update(dt)` to update the animation each frame and `render({x,y})` to draw the animation at {x,y}.

```js
animation.update(dt);

animation.render({
  x: 100,
  y: 100,
  // render the animation on a different context that is not kontra.context
  context: document.querySelector('.altCanvas').getContext('2d');
});
```

You can also pause, stop, and play the animation.

```js
animation.pause();  // won't update, but will still render
animation.stop();   // won't update or render
animation.play();   // resumes updating and rendering
```