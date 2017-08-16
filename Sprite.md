**The wiki has been deprecated. Please refer to the [online docs](https://straker.github.io/kontra/) for all Kontra resources.**

`kontra.sprite` is a small but versatile way to update and draw your game objects. It can handle simple rectangles, images, and sprite sheet animations. It can be used for your main player object as well as tiny particles for a particle engine.
 
A sprite has three [[vectors|Vector]]: a position (x,y), velocity (dx, dy), and acceleration (ddx, ddy), which all default to 0. 

## Rect Sprite

Pass a color and width and height to create a basic rect sprite.

```js
var sprite = kontra.sprite({
  // position
  x: 100,
  y: 100,
  // velocity
  dx: 2,
  dy: 0,
  // acceleration
  ddx: 0,
  ddy: 0,
  // render the sprite on a different context that is not kontra.context
  context: document.querySelector('.altCanvas').getContext('2d');
  // basic rect sprite properties
  color: red,
  width: 10,
  height :10
});
```

Use `update(dt)` to update the sprite and `render()` to draw it.

## Image Sprite

Pass an image to the sprite to have it draw the image.

```js
var sprite = kontra.sprite({
  x: 100,
  y: 100,
  image: kontra.images.ship
});
```

## Animation Sprite

Pass an animation to the sprite to have it draw a sequence of images.

Animations must be an object where the key is the name of the animation and the value is an animation object with a `width` and `height` property (which designate the width and height of the animation image) as well as `update(dt)` and `render({x, y})` functions.

*See [[sprite sheet|SpriteSheet]] for more information on creating sprite sheets and animations.*

```js
var spriteSheet = kontra.spriteSheet({
  // ...
});

var sprite = kontra.sprite({
  x: 100,
  y: 100,
  animations: {
    'walk': spriteSheet.animations.walk
  }
});
```

Use `playAnimation(name)` to play a specific animation.

```js
sprite.playAnimation('walk');
```

## timeToLive and isAlive

When working in conjunction with the [[object pool|Pool]], use `timeToLive` to set how many frames the sprite should be alive before it dies. This works great for particles and bullets.

To kill the sprite early, set `timeToLive` to 0.

```js
var sprite = kontra.sprite({
  // sprite should be alive for 130 frames
  timeToLive: 130
});

sprite.isAlive();  //=> true

sprite.timeToLive = 0;

sprite.isAlive();  //=> false
```

## Advanced update and render

You can also pass `update(dt)` and `render()` functions to the sprite to override the default behavior. 

If you still want to move the spite normally inside the update call, use `this.advance(dt)`. If you still want to draw the sprite normally inside the render call, use `this.draw()`.

```js
numberOfTicks = 0;

var sprite = kontra.sprite({
  update: function(dt) {
    numberOfTicks++;
    this.position.y = (250 * Math.sin(numberOfTicks * 0.5 * Math.PI)) + 350;

    // move the sprite normally
    this.advance();
  },
  render: function() {
    // draw the sprite normally
    this.draw();
  }
});
```

## Additional properties

If you need additional properties attached to the sprite, just add them to the passed object.

```js
var sprite = kontra.sprite({
  update: {
    console.log(this.foo);  //=> 'bar'
  },
  // additional sprite properties
  foo: 'bar'
});
```