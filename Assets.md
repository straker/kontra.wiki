**The wiki has been deprecated. Please refer to the [online docs](https://straker.github.io/kontra/) for all Kontra resources.**

*Assets come from [kontra-asset-loader](https://github.com/straker/kontra-asset-loader)*

You can load an asset or a group of assets by calling `kontra.loadAssets`. It returns a [Promise](https://www.promisejs.org/) which you can use to add a callback function when all assets have loaded, as well as an error function and progress function.

```js
kontra.loadAssets("path/to/image.png", "path/to/audio.mp3", "path/to/data.json").then(
function finishCallback() {
  console.log("Finished loading all assets.");
}, function errorCallback(err) {
  console.error(err.message);
}, function progressCallback(progress) {
  console.log("Loaded " + progress.loaded + " of " + progress.total + " assets.");
});
```

When loading audio assets, you can specify multiple formats and Kontra Asset Loader will determine which format to load based on the current browser's support.

```js
kontra.loadAssets(["audio/music.mp3", "audio/music.aac", "audio/music.ogg"]);
```

Once loaded, assets can be accessed by their name or URL from `kontra.images` for image files, `kontra.audios` for audio files, and `kontra.data` for json files.

```js
kontra.loadAssets("car.png", "music.mp3", "level.json");

context.drawImage(kontra.images.car, 0, 0);
context.drawImage(kontra.images["car.png"], 0, 0);

kontra.audios.music.play();
kontra.audios["music.mp3"].play();

canvas.width = kontra.data.level.width;
canvas.width = kontra.data["level.json"].width;
```

If you load multiple audio formats, you should not access the audio by URL as you won't know which audio format was loaded by the browser.

If you use folders in your asset path, the name and URL will also include the folder.

```js
kontra.loadAssets("images/car.png");

kontra.images["images/car"];
kontra.images["images/car.png"];
```

You can offset the use of folders by setting `kontra.assetPaths.images`, `kontra.assetPaths.audios`, or `kontra.assetPaths.data`. The asset path will be appended to each asset request URL, so you can load the asset without needing to specify the folder. Accessing the asset by its URL will still use the folder however.

```js
kontra.assetPaths.images = "images/";  //=> always end the path with a /
kontra.loadAssets("car.png");          //=> file located at images/car.png

kontra.images["car"];                  //=> can now access by just its name
kontra.images["images/car.png"];       //=> the URL will still use the folder though
```