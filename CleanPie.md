### `CleanSegment(x, y, radius, angleStart, angleEnd)`

**Returns:** Segment struct

|Name        |Datatype|Purpose                                                       |
|------------|--------|--------------------------------------------------------------|
|`x`         |number  |x-coordinate of the segment's center                          |
|`y`         |number  |y-coordinate of the segment's center                          |
|`radius`    |number  |Radius of the segment, in pixels                              |
|`angleStart`|number  |Start angle for the visible portion of the segment, in degrees|
|`angleEnd`  |number  |End angle for the visible portion of the segment, in degrees  |

**N.B.** A shape will only draw when you call the [`.Draw()`](CleanSegment#Draw) method.

&nbsp;

Segments have the following methods:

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

### `.BlendRadial(colorInner, alphaInner, colorOuter, alphaOuter)`

**Returns:** `self`

|Name        |Datatype|Purpose                        |
|------------|--------|-------------------------------|
|`colorInner`|[24-bit color](https://docs2.yoyogames.com/source/_build/3_scripting/4_gml_reference/drawing/colour/index.html)|Inner color of the Circle      |
|`alphaInner`|number  |Inner alpha value of the circle|
|`colorOuter`|[24-bit color](https://docs2.yoyogames.com/source/_build/3_scripting/4_gml_reference/drawing/colour/index.html)|Outer color of the Circle      |
|`alphaOuter`|number  |Outer alpha value of the circle|

&nbsp;

### `.Border(thickness, color, alpha)`

**Returns:** `self`

|Name       |Datatype|Purpose                       |
|-----------|--------|------------------------------|
|`thickness`|number  |Width of the border, in pixels|
|`color`    |[24-bit color](https://docs2.yoyogames.com/source/_build/3_scripting/4_gml_reference/drawing/colour/index.html)|Color of the border           |
|`alpha`    |number  |Alpha of the border           |

&nbsp;

### `.Rounding(radius)`

**Returns:** `self`

|Name    |Datatype|Purpose                                                                                             |
|--------|--------|----------------------------------------------------------------------------------------------------|
|`radius`|number  |Radius of the rounding on corners, in pixels. A value equal to or less than `0` removes all rounding|