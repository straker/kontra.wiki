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

Animations must be an object where the key is the name of the animation and the value is an object that defines the frames for the animation and frame speed, which is how many frames to wait before transitioning the animation to the next frame.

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
      frameSpeed: 4
    },
    moonWalk: {
      frames: '6..2',  // descending consecutive frame animation (frames 6-2, inclusive)
      frameSpeed: 4
    },
    jump: {
      frames: [7, 12, 2],  // non-consecutive frame animation
      frameSpeed: 3
    },
    attack: {
      frames: ['8..10', 13, '10..8'],  // you can also mix and match, in this case frames [8,9,10,13,10,9,8]
      frameSpeed: 2
    }
  }
});
```

Once the animations are created, you can use `sheet.animations[name]` to get the animation.

```js
var walk = sheet.animations.walk;
```

This will return a [[kontra.animation||Animation]] object.