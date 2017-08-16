**The wiki has been deprecated. Please refer to the [online docs](https://straker.github.io/kontra/) for all Kontra resources.**

`kontra.quadtree` is a 2d spatial partitioning data structure. Use it to quickly group objects by their position for faster collision checking.

```js
var quadtree = kontra.quadtree({
  // maximum number of objects before the tree will split
  maxObjects: 25,
  // maximum depth of the tree
  maxDepth: 3
});
```

Use `clear()` to clear all objects from the quadtree every frame, and `add()` to add objects to the quadtree. You can add any number of objects or lists of objects. Objects added to the quadtree must have either an `x` and `y` property or a `position.x` and `position.y` property.

```js
var player = {
  // ...
}

// group of enemies
var enemies = [
  // ...
]

function update() {
  quadtree.clear();
  quadtree.add(player, enemies);
}
```

## Getting objects from the quadtree

Use `get(object)` to get a list of objects that are in the same node as the object. **Note:** if the passed object is also part of the quadtree, it will return the passed object in the results.

```js
quadtree.get(player);  //=> [player, enemy, enemy];
```

## Rendering the tree

If you need to debug the quadtree, you can use `render()` to draw all its nodes.