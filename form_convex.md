### `form_convex(pointArray)`

**Returns:** Convex polygon struct

|Argument|Name        |Purpose                                                 |
|--------|------------|--------------------------------------------------------|
|0       |`pointArray`|Array of x/y coordinates that defines a fan of triangles|

*Unless you are using [batching](Functions-(Batching)), a Form shape will only draw when you call the [`.draw()`](https://github.com/JujuAdams/Form/wiki/form_line#draw) method.*

&nbsp;

Conve polygons have the following methods:

&nbsp;

### `.draw()`

|Argument|Name|Purpose|
|--------|----|-------|
|None    |    |       |

&nbsp;

### `.blend(color, alpha)`

|Argument|Name   |Purpose                   |
|--------|-------|--------------------------|
|0       |`color`|Color of the polygon      |
|1       |`alpha`|Alpha value of the polygon|

&nbsp;

### `.blend_ext(blendArray)`

|Argument|Name        |Purpose                                                          |
|--------|------------|-----------------------------------------------------------------|
|0       |`pointArray`|Array of color/alpha pairs corresponding to points on the polygon|

&nbsp;

### `.border(thickness, color, alpha)`

|Argument|Name       |Purpose                       |
|--------|-----------|------------------------------|
|0       |`thickness`|Width of the border, in pixels|
|1       |`color`    |Color of the border           |
|2       |`alpha`    |Alpha of the border           |

&nbsp;

### `.rounding(radius)`

|Argument|Name    |Purpose                                                                                             |
|--------|--------|----------------------------------------------------------------------------------------------------|
|0       |`radius`|Radius of the rounding on corners, in pixels. A value equal to or less than `0` removes all rounding|