**The wiki has been deprecated. Please refer to the [online docs](https://straker.github.io/kontra/) for all Kontra resources.**

`kontra.store` is a simple interface to Local Storage based on [store.js](https://github.com/marcuswestin/store.js).

It provides four functions: `set(key, value)`, `get(key)`, `remove(key)`, and `clear()` for setting, retrieving, and removing values from Local Storage and for clearing it completely.

```js
kontra.store.set('highScore', 0);

kontra.store.get('highScore');  //=> 0

kontra.store.remove('highScore');

kontra.store.get('highScore');  //=> null

kontra.store.clear();
```