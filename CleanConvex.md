### `CleanConvex(pointArray)`

**Returns:** Convex polygon struct

|Argument|Name        |Purpose                                               |
|--------|------------|------------------------------------------------------|
|0       |`pointArray`|Array of x/y coordinates that defines a convex polygon|

**N.B.** A shape will only draw when you call the [`.Draw()`](CleanConvex#Draw) method. Convex polygons must have their coordinates defined in a clockwise order.

&nbsp;

Convex polygons have the following methods:

&nbsp;

### `.Draw()`

|Argument|Name|Purpose|
|--------|----|-------|
|None    |    |       |

&nbsp;

### `.Blend(color, alpha)`

|Argument|Name   |Purpose                   |
|--------|-------|--------------------------|
|0       |`color`|Color of the polygon      |
|1       |`alpha`|Alpha value of the polygon|

&nbsp;

### `.BlendExt(blendArray)`

|Argument|Name        |Purpose                                                          |
|--------|------------|-----------------------------------------------------------------|
|0       |`blendArray`|Array of color/alpha pairs corresponding to points on the polygon|

Multi-vertex blending uses triangle-based interpolation and can look ugly with large differences in colour. Use with caution!

&nbsp;

### `.Border(thickness, color, alpha)`

|Argument|Name       |Purpose                       |
|--------|-----------|------------------------------|
|0       |`thickness`|Width of the border, in pixels|
|1       |`color`    |Color of the border           |
|2       |`alpha`    |Alpha of the border           |

&nbsp;

### `.Rounding(radius)`

|Argument|Name    |Purpose                                                                                             |
|--------|--------|----------------------------------------------------------------------------------------------------|
|0       |`radius`|Radius of the rounding on corners, in pixels. A value equal to or less than `0` removes all rounding|