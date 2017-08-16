**The wiki has been deprecated. Please refer to the [online docs](https://straker.github.io/kontra/) for all Kontra resources.**

Don't need everything Kontra.js provides? Just use `gulp build` to create a custom build of just what you need for your game. Make sure you `npm install` first.

```
npm install

gulp build

=================================
    Custom Build of Kontra.js
=================================

Use --files to select which modules to build:
(modules shown in parentheses are a dependency of the module and will be automatically installed)

       assets  -  Load images, audio, and data assets (qLite)
  assetBundle  -  List of assets to be loaded later (assets)
assetManifest  -  File that defines all assets and bundles (assetBundle)
     gameLoop  -  Update and render the game
     keyboard  -  Keyboard input handler
         pool  -  Object pool for object reuse
     quadtree  -  2D spatial partition for storing objects by their positions
       sprite  -  Object for drawing rectangles, images, and sprite sheet animations
  spriteSheet  -  Sprite sheets and sprite animations
   tileEngine  -  Tile engine for rendering tilesets
        store  -  Local Storage interface for ease of use
        qLite  -  Promise library

Example: --files gameLoop,keyboard,sprite,pool

# builds kontra.build.js and kontra.build.min.js
gulp build --files gameLoop,keyboard,sprite,pool 
```