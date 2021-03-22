[[sampleEllipse.png]]

&nbsp;

### `CleanEllipse(x, y, radiusX, radiusY)`

**Returns:** Ellipse struct

|Name     |Datatype|Purpose                                  |
|---------|--------|-----------------------------------------|
|`x`      |number  |x-coordinate of the ellipse's center     |
|`y`      |number  |y-coordinate of the ellipse's center     |
|`radiusX`|number  |Radius of the ellipse's x-axis, in pixels|
|`radiusY`|number  |Radius of the ellipse's y-axis, in pixels|

**N.B.** A shape will only draw when you call the [`.Draw()`](CleanEllipse#Draw) method.

&nbsp;

Ellipse structs have the following methods:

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
|`colorInner`|[24-bit color](https://docs2.yoyogames.com/source/_build/3_scripting/4_gml_reference/drawing/colour/index.html)|Inner color of the shape      |
|`alphaInner`|number  |Inner alpha value of the shape|
|`colorOuter`|[24-bit color](https://docs2.yoyogames.com/source/_build/3_scripting/4_gml_reference/drawing/colour/index.html)|Outer color of the shape      |
|`alphaOuter`|number  |Outer alpha value of the shape|

&nbsp;

### `.Border(thickness, color, alpha)`

**Returns:** `self`

|Name       |Datatype|Purpose                       |
|-----------|--------|------------------------------|
|`thickness`|number  |Width of the border, in pixels|
|`color`    |[24-bit color](https://docs2.yoyogames.com/source/_build/3_scripting/4_gml_reference/drawing/colour/index.html)|Color of the border           |
|`alpha`    |number  |Alpha of the border           |