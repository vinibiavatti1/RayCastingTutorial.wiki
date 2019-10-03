### Difference

Many people think that RayTracinng is the same of RayCasting, but the correct context of it is that the RayCasting is a sub-class of the RayTracing concept. RayTracing “determines the visibility of surfaces by tracing imaginary rays of light from viewer’s eye to the object in the scene” (Foley 701). The difference between these terms are:

|RayCasting|RayTracing|
|---|---|
|Fast and can be used for low performance devices|Slow for the amout of processing it needs to calcule|
|Not realistic. This works with "blocks"|Realistic, every canvas pixel is calculated|
|Can process simple geometric shapes only|Can render almost every shape|
|The result image is stored on RAM memory|The result genneraly is stored on disk memory|
|Easy to implement|Complex to implement|

### RayCasting

<img src="https://andorsaga.files.wordpress.com/2014/01/raycasting.png" width="400px" height="300px" alt="RayCasting example" />

### RayTracing

<img src="https://graphics.stanford.edu/courses/cs348b-competition/cs348b-01/bottle/out_whitted_400.jpg" width="400px" height="300px" alt="RayTracing example" />