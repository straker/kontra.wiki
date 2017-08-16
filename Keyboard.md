**The wiki has been deprecated. Please refer to the [online docs](https://straker.github.io/kontra/) for all Kontra resources.**

`kontra.keys` provides a simple interface to the keyboard. Use `pressed(keys)` to check if a key is being pressed or a combination of keys is being pressed.

```js
function update() {
  if (kontra.keys.pressed('left')) {
    // move left
  }

  if (kontra.keys.pressed('ctrl+r')) {
    // reload gun
  }
}
```

## Bind keys

If you need to subscribe to keyboard events outside of the game loop, use `bind(keys)`. Use `unbind(keys)` to unsubscribe.

```js
kontra.keys.bind('p', function() {
  // pause or unpause the game loop
});

// also accepts an array of keys
kontra.keys.bind(['space','enter'], function() {
  // fire
});

kontra.keys.unbind('p');
kontra.keys.unbind(['space','enter']);
```

## Available keys

- a-z
- 0-9
- f1-f20
- numpad0-numpad9
- backspace, tab, enter, shift, ctrl, alt, capslock, esc, space, pageup, pagedown, end, home ,left, up, right, down, insert, delete, leftwindow, rightwindow, select, numlock, scrolllock
- *+-./;=,-.\`[]'
- ~!@#$%^&*(){}:"<>?