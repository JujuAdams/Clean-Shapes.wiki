[[sampleConvex.png]]

&nbsp;

### `CleanConvex(pointArray)`

**Returns:** Convex polygon struct

|Name        |Datatype|Purpose                                               |
|------------|--------|------------------------------------------------------|
|`pointArray`|array   |Array of x/y coordinates that defines a convex polygon|

**N.B.** A shape will only draw when you call the [`.Draw()`](CleanConvex#Draw) method. Convex polygons must have their coordinates defined in a clockwise order.

&nbsp;

Convex polygon structs have the following methods:

&nbsp;

### `.Draw()`

**Returns:** N/A (`undefined`)

|Name|Datatype|Purpose|
|----|--------|-------|
|None|        |       |

&nbsp;

### `.Blend(color, alpha)`

**Returns:** `self`

|Name   |Datatype|Purpose                 |
|-------|--------|------------------------|
|`color`|[24-bit color](https://docs2.yoyogames.com/source/_build/3_scripting/4_gml_reference/drawing/colour/index.html)|Color of the shape|
|`alpha`|number  |Alpha value of the shape|

&nbsp;

### `.BlendExt(blendArray)`

**Returns:** `self`

|Name        |Datatype|Purpose                                                          |
|------------|--------|-----------------------------------------------------------------|
|`blendArray`|array   |Array of color/alpha pairs corresponding to points on the polygon|

Multi-vertex blending uses triangle-based interpolation and can look ugly with large differences in colour. Use with caution!

&nbsp;

### `.Border(thickness, color, alpha)`

**Returns:** `self`

|Name       |Datatype|Purpose                       |
|-----------|--------|------------------------------|
|`thickness`|number  |Width of the border, in pixels|
|`color`    |[24-bit color](https://docs2.yoyogames.com/source/_build/3_scripting/4_gml_reference/drawing/colour/index.html)|Color of the border           |
|`alpha`    |number  |Alpha of the border           |

&nbsp;

### `.BorderExt(thickness, borderArray)`

**Returns:** `self`

|Name         |Datatype|Purpose                                                                 |
|-------------|--------|------------------------------------------------------------------------|
|`thickness`  |number  |Width of the border, in pixels                                          |
|`borderArray`|array   |Array of border color/alpha pairs corresponding to points on the polygon|

&nbsp;

### `.Rounding(radius)`

**Returns:** `self`

|Name    |Datatype|Purpose                                                                                             |
|--------|--------|----------------------------------------------------------------------------------------------------|
|`radius`|number  |Radius of the rounding on corners, in pixels. A value equal to or less than `0` removes all rounding|