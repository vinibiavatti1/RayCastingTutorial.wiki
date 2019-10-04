### Starting

To create the RayCasting logic we will use some trigonometry functions like `Math.sin` and `Math.cos`. These functions works with radian values, not degrees. We are using degree values in the attributes. So, the first thing to do is to create a function that converts the degree value to radian value. We can use the formula below for this:

Formula: `degree * π / 180`

With the formula as base, we will create the function:

```js
/**
 * Cast degree to radian
 * @param {degree} degree 
 */
function degreeToRadians(degree) {
    let pi = Math.PI;
    return degree * pi / 180;
}
```