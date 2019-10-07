### Memory Textures

In this step, we will draw the wall based on some texture. This texture will be written inside the code so, it will be a integer matrix, where each number will identifier some color. This step is not so hard, but I recommend you to understand about _module_ (%) operator. This operator is used to get the position in some number interval, without the number gets out of the interval bounds.

> Note: We will not load external textures in this step to make our work easier, but in other tutorial we will use external texture files to put in out RayCasting.

To start this step, we will add some new attributes for out data. The new root atributte will be a list of textures, and each list item will have some data of the textures like `width`, `height`, `bitmap` and `colors list`. Check the table to understand what each attribute is.

|Attribute|Description|
|---|---|
|Texture width|The width of the bitmap|
|Texture height|The height of the bitmap|
|Texture bitmap|The bitmap (integer matrix) of the texture|
|Texture colors|The list of the colors that correspond to the integer in the bitmap matrix position|

> Note: We will use just one texture, but you can add more to use in your map. 

The addictional code will be:

```js
// Data
let data = {
    // ...
    textures: [
        {
            width: 8,
            height: 8,
            bitmap: [
                [1,1,1,1,1,1,1,1],
                [0,0,0,1,0,0,0,1],
                [1,1,1,1,1,1,1,1],
                [0,1,0,0,0,1,0,0],
                [1,1,1,1,1,1,1,1],
                [0,0,0,1,0,0,0,1],
                [1,1,1,1,1,1,1,1],
                [0,1,0,0,0,1,0,0]
            ],
            colors: [
                "rgb(255, 241, 232)",
                "rgb(194, 195, 199)",
            ]
        }
    ]
}
```

The textured we used has 8x8 dimension, but you can create bigger textures. Don't forget that bigger textures will need more render processing. This texture represents a brick wall, but you can change the bitmap as you want.

The logic of the texture processing in RayCasting can be separated as topics. This logic will works in the `rayCasting()` function:

- Get the texture X position based on each throwed ray coordinates
- Change the wall drawer function to it uses the texture colors

After discover the wall height, we will get the x coordinate of the texture based on ray coordinates. This is necessary to discover what is the texture strip we will use to draw in our projection. We have to multiply the position by the texture width to make the texture has the same wall width. After it, we will use the _module_ (%) operator to keep the x-axis inside the texture width interval. For example:

1. Ray coordinates: `ray.x = 15` and `ray.y = 23`
2. Texture size: `texture.width = 8`
3. Texture width position: `position = (ray.x + ray.y) * texture.width`, `position = (15 + 23) * 8`, `position = 304`
4. Texture interval offset: `position = position % texture.width`, `position = 304 % 8`, `position = 0`
5. The column zero `0` of our texture will be used for the strip render

In our code, we will add these lines after get the wall height value:

```js
// ...

// Wall height
let wallHeight = Math.floor(data.projection.halfHeight / distance);

// Get texture
let texture = data.textures[wall - 1];

// Calcule texture position
let texturePositionX = Math.floor((texture.width * (ray.x + ray.y)) % texture.width);

// ...
```

> Note: Remember that we have to