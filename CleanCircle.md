### `CleanCircle(x, y, radius)`

**Returns:** Circle struct

|Argument|Name    |Purpose                            |
|--------|--------|-----------------------------------|
|0       |`x`     |x-coordinate of the circle's center|
|1       |`y`     |y-coordinate of the circle's center|
|2       |`radius`|Radius of the circle, in pixels    |

**N.B.** A shape will only draw when you call the [`.Draw()`](CleanCircle#Draw) method.

&nbsp;

Circles have the following methods:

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