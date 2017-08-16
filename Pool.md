**The wiki has been deprecated. Please refer to the [online docs](https://straker.github.io/kontra/) for all Kontra resources.**

Use `kontra.pool` for memory efficient object reuse. You must pass the `create` parameter which is a function that will return the object to use in the pool. 

Each pooled object must implement the functions `update(dt)`, `render()`, `init(properties)`, and `isAlive()`. `isAlive()` should return `true` when the object is currently in use.

```js
var pool = kontra.pool({
  create: function() {
    return {
      update: function() {
        this.x += this.dx;
      },
      render: function() {
        kontra.context.fillStyle = this.color;
        kontra.context.fillRect(this.x, this.y, this.width, this.height);
      },
      init: function(properties) {
        for (var prop in properties) {
          this[prop] = properties[prop];
        }
      },
      isAlive: function() { 
        return this.x < 200; 
      }      
    };
  },
  // maximum number of objects to hold in the pool (defaults to Infinity)
  maxSize: 10
});
```

The pool will start with just one object, but will grow as more objects are requested until it reaches `maxSize`. If you want the pool to start filled, use `fill: true`.

Use `update(dt)` to update all objects in the pool and `render()` to draw all objects in the pool.

## Using objects in the pool

Use `get(properties)` to use an object from the pool, which will call the `object.init(properties)` function of the object. Use `object.init(properties)` to configure the object every time it's requested.

```js
pool.get({
  x: 100,
  y: 100,
  dx: 2,
  width: 10,
  height: 10,
  color: 'red'
});
```

## Get all alive objects and clearing the pool

Use `getAliveObjects()` to return a list of objects that are in use (i.e. `isAlive()` returns `true`).

Use `clear()` to remove all objects from the pool.

## Additional properties

If you need additional properties passed to the `create()` function, use `createProperties`.

```js
var pool = kontra.pool({
  create: function(properties) {
    return properties.obj;
  },
  // will be passed to the create function every time a new object is created in the pool
  createProperties: {
    obj: {
      // ..
    }
  }
});
```