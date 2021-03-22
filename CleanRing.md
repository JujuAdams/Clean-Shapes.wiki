[[sampleRing.png]]

&nbsp;

### `CleanRing(x, y, radius, thickness)`

**Returns:** Ring struct

|Name       |Datatype|Purpose                          |
|-----------|--------|---------------------------------|
|`x`        |number  |x-coordinate of the ring's center|
|`y`        |number  |y-coordinate of the ring's center|
|`radius`   |number  |Radius of the ring, in pixels    |
|`thickness`|number  |Thickness of the ring, in pixels |

**N.B.** A shape will only draw when you call the [`.Draw()`](CleanCircle#Draw) method.

&nbsp;

Ring structs have the following methods:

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

### `.Border(thickness, color, alpha)`

**Returns:** `self`

|Name       |Datatype|Purpose                       |
|-----------|--------|------------------------------|
|`thickness`|number  |Width of the border, in pixels|
|`color`    |[24-bit color](https://docs2.yoyogames.com/source/_build/3_scripting/4_gml_reference/drawing/colour/index.html)|Color of the border           |
|`alpha`    |number  |Alpha of the border           |