**The wiki has been deprecated. Please refer to the [online docs](https://straker.github.io/kontra/) for all Kontra resources.**

`tileEngine` is used to draw tilesets maps.

When you create a tile engine, you must pass it the `width` and `height` of the tile map (in tiles).

```js
var tileEngine = kontra.tileEngine({
  // size of the map (in tiles)
  width: 100,
  height: 50,
  // size of each tile
  tileWidth: 32,
  tileHeight: 32,
  // render the sprite on a different context that is not kontra.context
  context: document.querySelector('.altCanvas').getContext('2d');
});
```

If the tile map is larger than your view screen, you can use `sx` and `sy` to specify where to start drawing the tile map relative to the view screen.

```js
var tileEngine = kontra.tileEngine({
  width: 100,
  height: 50,
  tileWidth: 32,
  tileHeight: 32,
  // draw the tile map 50 pixels from the left and centered vertically
  sx: 50,
  sy: (50 * 32 / 2) - (kontra.canvas.height / 2)  // tile map height (50) * tile height (32)
});
```

## Adding tilesets

Use `addTileset(tileset)` to add a tileset to the tile engine. Tilesets must be an object that defines the tileset image and the first grid number the tileset uses to determine the tile to draw.

```js
tileEngine.addTileset({
  image: kontra.images.tileset,
  firstGrid: 1
});
```

## Adding layers

Use `addLayer(layer)` after all tilesets have been added to add a layer to the tile engine. Layers must be an object that defines the name of the layer and the layer tile data (array of tile grids). Pass `zIndex` to specify draw order for each layer (higher numbers will be drawn last, i.e. on top).

```js
tileEngine.addLayer({
  name: 'ground',
  data: [0,0,0,0,1,2,3,4,0,0,0,0],  // can also be a 2D array
  zIndex: 1
});
```

If you do not want the layer to be drawn (for example, you want to draw it manually later), pass `render: false`.

## Drawing the tile engine

Once layers have been added, use `render()` to draw the tile engine. If you need to change how the tile engine is clipped to the view screen, just update `sx` and `sy`.

```js
tileEngine.render();

tileEngine.sx += 3;  // move the tile map 3 pixels to the right;

tileEngine.render();
```

To manually draw a layer of the tile engine (for example, to draw the layer above the player), use `renderLayer(name)`.

```js
tileEngine.renderLayer('ground');
```

## Accessing tiles

You can use `tileAtLayer(name, position)` to get the tile grid at the position (x,y) or (row,col) in the specified layer. `x` and `y` are not relative to the tile map but are instead relative to the view screen. The function will take into account the `sx` and `sy` clipping of the tile map.

```js
// ground data: [0,0,0,0,1,2,3,4,0,0,0,0]
// tile size: 32x32
tileEngine.tileAtLayer('ground', {x: 30, y: 30});  //=> 0

tileEngine.sx = 130;

tileEngine.tileAtLayer('ground', {x: 30, y: 30});  //=> 2
tileEngine.tileAtLayer('ground', {row; 0, col: 0});  //=> 2
```

## Get row or column from position

Use `getRow(y)` or `getCol(x)` to get the row or column from the x,y position.

```js
// tile size: 32x32
getRow(60);  //=> 1
```
 
## Tile collision

You can use `layerCollidesWith(name, object)` to determine if an object collides with any tile in the specified layer. The object can either be a [[sprite|Sprite]] or an object that defines `x`, `y`, `width`, and `height` properties. Again, `x` and `y` are relative to the view screen and the function will take into account the `sx` and `sy` clipping of the tile map.

```js
var object = {
  x: 30,
  y: 0,
  width: 32,
  height: 32,
}

// ground data: [0,0,0,0,1,2,3,4,0,0,0,0]
// tile size: 32x32
tileEngine.layerCollidesWith('ground', object);  //=> false

tileEngine.sx = 130;

tileEngine.layerCollidesWith('ground', object);  //=> true
```