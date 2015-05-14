# Creating a Sprite

## Rect Sprite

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
  // basic rect sprite
  color: red,
  width: 10,
  height :10
});
```

## Image Sprite

```js
var sprite = kontra.sprite({
  x: 100,
  y: 100,
  image: kontra.images.ship
});
```

## Animation Sprite

```js
var spriteSheet = kontra.spriteSheet({
  // ...
});

var sprite = kontra.sprite({
  x: 100,
  y: 100,
  animations: spriteSheet.animations.walk
});
```

## Extending the Sprite

```js
var sprite = kontra.sprite({
  // additional sprite properties
  properties: {
    hello: 'goodbye'
  },
  // 
});
```