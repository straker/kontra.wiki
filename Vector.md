**The wiki has been deprecated. Please refer to the [online docs](https://straker.github.io/kontra/) for all Kontra resources.**

`kontra.vector` is a simple 2d vector object. It only has two properties: `x` and `y`.

Use `set(x,y)` to set x and y, `add(vector, dt)` to add one vector to another, and `clamp(xMin, yMin, xMax, yMax)` to clamp the x and y values between two points.

**Note:** `clamp()` will only work if you use the `add()` function. If you try to add to the `x` or `y` property directly (i.e. `vector.position.x += 3`), it will not work.

```js
var vector = kontra.vector({x: 100, y: 100});

vector.add({x: 2, y: 2});

console.log(vector); //=> {x: 102, y: 102}

vector.clamp(0, 0, 100, 100);

vector.add({x: 2, y: 2});

console.log(vector); //=> {x: 100, y: 100}
```