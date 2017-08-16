**The wiki has been deprecated. Please refer to the [online docs](https://straker.github.io/kontra/) for all Kontra resources.**

`kontra.spriteSheet` is used to animate a sequence of images from a single image. 

When you create a sprite sheet, you must pass an image as well as `frameWidth` and `frameHeight`.

```js
var sheet = kontra.spriteSheet({
  image: spriteSheetImage,
  // width and height of each frame of the sprite sheet
  frameWidth: 125,
  frameHeight: 125
});
```

To create animations from the spite sheet, use `createAnimations(animations)` or just pass an `animations` property on creation.

Animations must be an object where the key is the name of the animation and the value is an object that defines the frames for the animation and frame rate (fps).

```js
var sheet = kontra.spriteSheet({
  image: img, 
  frameWidth: 16, 
  frameHeight: 16
  animations: {
    idle: {
      frames: 1  // single frame animation
    },
    walk: {
      frames: '2..6',  // ascending consecutive frame animation (frames 2-6, inclusive)
      frameRate: 20
    },
    moonWalk: {
      frames: '6..2',  // descending consecutive frame animation (frames 6-2, inclusive)
      frameRate: 20
    },
    jump: {
      frames: [7, 12, 2],  // non-consecutive frame animation
      frameRate: 10
    },
    attack: {
      frames: ['8..10', 13, '10..8'],  // you can also mix and match, in this case frames [8,9,10,13,10,9,8]
      frameRate: 10
    }
  }
});
```

Once the animations are created, you can use `sheet.animations[name]` to get the animation.

```js
var walk = sheet.animations.walk;
```

This will return a [[kontra.animation|Animation]] object.

## Clone an animation

If more than one sprite needs to use the same sprite sheet, use `sheet.animstion[name].clone()` to get a copy of the animation.

```js
var sprite1 = kontra.sprite({
  animations: {
    walk: sheet.animations.walk.clone()
  }
});

var sprite2 = kontra.sprite({
  animations: {
    walk: sheet.animations.walk.clone()
  }
});
```