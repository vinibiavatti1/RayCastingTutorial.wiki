### Introduction

In the previous tutorial we learned how to show textures on the walls. In this tutorial we will use file textures images to put the image data in the wall. This is not hard, we will use almost all of implemented things we did previously. Here, more functions will be created to get the image data and load it to memory.

> Hint: The image data is an array with the pixel values of some image. In HTML5 canvas image data, the pixels are positioned for each index of the array. For example, if we have a 1x1 image, the data of it would has a size of 4. The array would be [R, G, B, Alpha].

**Important:** If you run the code without use a server, a CORS error will be throwed in the browser because the external images we will import. Check [this](https://pt.wikipedia.org/wiki/Cross-origin_resource_sharing) page for more details. I recommend you to start the project with a server. The server that I used is [lite-server](https://github.com/johnpapa/lite-server). You can use the apache server or [XAMPP](https://www.apachefriends.org/index.html) if you want.

### Lite Server

Lite-server: To use it, we will need to install the [nodejs](https://nodejs.org/en/). After install it, in the root of our project we will need to execute this shell command:

Shell Command: `$ npm install -g lite-server`

This command will install the server in our computer. After the installation, we just need to execute this command below to start our apllication in the server:

Shell Command: `$ lite-server`

### Textures

The first thing to do is import the image in the HTML DOM. This will guarantee that the image will be loaded when the page gets opened. The image we will use is the 16x16 image below:

Image: `texture.png`

<img src="https://uploaddeimagens.com.br/images/002/407/491/full/texture.png?1570635186" alt="The texture will be used for this tutorial"/>

Put this image file on your project folder and load this with this html:

File: `raycasting.html`

```html
<!-- ... -->
<body>
    <img id="texture" src="texture.png" style="display: none">
</body>
<!-- ... -->
```

> Note: We need to hide the image, otherwise every texture we import in out application will appear in the page.

After it, we will define this image in our attributes. The texture session will be used for it too.

```js
// Data
let data = {
    // ...
    textures: [
        // ...
        {
            width: 16,
            height: 16,
            id: "texture",
            data: null
        }
    ]
}
```

The texture is in the position 2 (two) in the `textures` attribute. This means that the identifier for this texture is 2 (two) so, we have to change the map matrix to define this identifier for the walls:

```js
// Data
let data = {
    // ...
    map: [
        [2,2,2,2,2,2,2,2,2,2],
        [2,0,0,0,0,0,0,0,0,2],
        [2,0,0,0,0,0,0,0,0,2],
        [2,0,0,2,2,0,2,0,0,2],
        [2,0,0,2,0,0,2,0,0,2],
        [2,0,0,2,0,0,2,0,0,2],
        [2,0,0,2,0,2,2,0,0,2],
        [2,0,0,0,0,0,0,0,0,2],
        [2,0,0,0,0,0,0,0,0,2],
        [2,2,2,2,2,2,2,2,2,2],
    ],
    // ...
}
```

Check that the data is null. This data will be loaded in the `loadTextures()` function that we will create. After define the texture, three new functions will be created. Check the table below for understand about these functions:

|Function|Description|
|---|---|
|`loadTextures()`|Iterate all textures defined in the `textures` attributes, and load the data of every texture|
|`getTextureData(texture)`|Get the pixel array of the texture. For it we will need to create a canvas in memory|
|`parseImageData(imageData)`|This function will transform the pixel array with the css color syntax|

The first function `loadTextures()` will iterate every texture we have and check the textures that is not in memory and load the data of it. To know if the texture is not in memory, just check the if there is the `id` property in the texture object.

```js
/**
 * Load textures
 */
function loadTextures() {
    for(let i = 0; i < data.textures.length; i++) {
        if(data.textures[i].id) {
            data.textures[i].data = getTextureData(data.textures[i]);
        }
    }
}
```

After it, we will create the `getTextureData(texture)` function. This function requests the texture to get the image element in the DOM, and put this image in a canvas. This canvas is needed to get the pixel data. Directally from image it is not possible. The steps of this function is:

- Get the image element from DOM by `texture.id`
- Create a canvas with the texture dimensions (`texture.width` and `texture.heigth`)
- Get the context of this canvas
- Draw the image in this canvas with the `drawImage` function
- The the image data from the canvas with the `getImageData()` function
- Parse this image data with the function we will create after it

```js
/**
 * Get texture data
 * @param {Object} texture 
 */
function getTextureData(texture) {
    let image = document.getElementById(texture.id);
    let canvas = document.createElement('canvas');
    canvas.width = texture.width;
    canvas.height = texture.height;
    let canvasContext = canvas.getContext('2d');
    canvasContext.drawImage(image, 0, 0, texture.width, texture.height);
    let imageData = canvasContext.getImageData(0, 0, texture.width, texture.height).data;
    return parseImageData(imageData);
}
```

The last function we will need to create is the `parseImageData(imageData)` function. This function is necessary to parse the image data array format to our format to be better to manipulate. We have to iterate each image data array index and create our array with css color syntax;

```js
/**
 * Parse image data to a css rgb array
 * @param {array} imageData 
 */
function parseImageData(imageData) {
    let colorArray = [];
    for (let i = 0; i < imageData.length; i += 4) {
        colorArray.push(`rgb(${imageData[i]},${imageData[i + 1]},${imageData[i + 2]})`);
    }
    return colorArray;
}
```

Nice! The next thing to do is to change the `drawTexture()` function to check if the image is in memory, or if this from file. To check it, again we can check if the texture object has the `id` property. If it has, we will get the color from the `texture.data` property, otherwise we will keep the way we get the colors from in memory textures.

```js
function drawTexture(x, wallHeight, texturePositionX, texture) {
    // ...
    for(let i = 0; i < texture.height; i++) {
        if(texture.id) {
            screenContext.strokeStyle = texture.data[texturePositionX + i * texture.width];
        } else {
            screenContext.strokeStyle = texture.colors[texture.bitmap[i][texturePositionX]];
        }
        // ...
    }
}
```

> Note: To get the index in array from matrix coordinates, we can use the `x + y * matrix.length` formula. This is applied in contexts that we have X and Y coodinates and an 1D array instead of 2D array (matrix).

To avoid the RayCasting running without the image loaded, we will have to put the `loadTextures()` and `main()` function calls in the `window.onload()` event. This will guarantee that the algorithm will start after every image get loaded.

```js
// Start
window.onload = function() {
    loadTextures();
    main();
}
```

Well, we can test the code now! This is an example of this implementation:

Scale 4:

<img src="https://uploaddeimagens.com.br/images/002/407/553/full/RayCasting_scale_4_texture.png?1570637961" alt="Example of RayCasting with textured walls and with scale of 4" width="400" height="300" />

Scale 1:

<img src="https://uploaddeimagens.com.br/images/002/407/557/full/RayCasting_scale_1_texture.png?1570637999" alt="Example of RayCasting with textured walls and with scale of 1" width="400" height="300" />

### Code

The entire code of this tutorial is:

```js
// Start
window.onload = function() {
    loadTextures();
    main();
}

/**
 * Load textures
 */
function loadTextures() {
    for(let i = 0; i < data.textures.length; i++) {
        if(data.textures[i].id) {
            data.textures[i].data = getTextureData(data.textures[i]);
        }
    }
}

/**
 * Get texture data
 * @param {Object} texture 
 */
function getTextureData(texture) {
    let image = document.getElementById(texture.id);
    let canvas = document.createElement('canvas');
    canvas.width = texture.width;
    canvas.height = texture.height;
    let canvasContext = canvas.getContext('2d');
    canvasContext.drawImage(image, 0, 0, texture.width, texture.height);
    let imageData = canvasContext.getImageData(0, 0, texture.width, texture.height).data;
    return parseImageData(imageData);
}

/**
 * Parse image data to a css rgb array
 * @param {array} imageData 
 */
function parseImageData(imageData) {
    let colorArray = [];
    for (let i = 0; i < imageData.length; i += 4) {
        colorArray.push(`rgb(${imageData[i]},${imageData[i + 1]},${imageData[i + 2]})`);
    }
    return colorArray;
}
```

So now, we can jump to the next tutorial! Awesome!

- Next: [[Intermediary Movement]]
- Previous: [[In Memory Textures]]