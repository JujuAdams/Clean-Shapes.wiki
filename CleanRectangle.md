[[sampleRectangle.png]]

&nbsp;

### `CleanRectangle(left, top, right, bottom)`

**Returns:** Rectangle struct

|Name    |Datatype|Purpose                                |
|--------|--------|---------------------------------------|
|`left`  |number  |x-coordinate of the top-left corner    |
|`top`   |number  |y-coordinate of the top-left corner    |
|`right` |number  |x-coordinate of the bottom-right corner|
|`bottom`|number  |y-coordinate of the bottom-right corner|

**N.B.** A shape will only draw when you call the [`.Draw()`](CleanRectangle#Draw) method.

&nbsp;

Rectangle structs have the following methods:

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

### `.Blend4(color1, alpha1, color2, alpha2, color3, alpha3, color4, alpha4)`

**Returns:** `self`

|Name    |Datatype|Purpose                         |
|--------|--------|--------------------------------|
|`color1`|[24-bit color](https://docs2.yoyogames.com/source/_build/3_scripting/4_gml_reference/drawing/colour/index.html)|Color at the top-left corner    |
|`alpha1`|number  |Alpha at the top-left corner    |
|`color2`|[24-bit color](https://docs2.yoyogames.com/source/_build/3_scripting/4_gml_reference/drawing/colour/index.html)|Color at the top-right corner   |
|`alpha2`|number  |Alpha at the top-right corner   |
|`color3`|[24-bit color](https://docs2.yoyogames.com/source/_build/3_scripting/4_gml_reference/drawing/colour/index.html)|Color at the bottom-left corner |
|`alpha3`|number  |Alpha at the bottom-left corner |
|`color4`|[24-bit color](https://docs2.yoyogames.com/source/_build/3_scripting/4_gml_reference/drawing/colour/index.html)|Color at the bottom-right corner|
|`alpha4`|number  |Alpha at the bottom-right corner|

&nbsp;

### `.Rotate(angle)`

**Returns:** `self`

|Name   |Datatype|Purpose                                                                 |
|-------|--------|------------------------------------------------------------------------|
|`angle`|number  |Rotation angle of the rectangle, around its geometric centre, in degrees|

&nbsp;

### `.Border(thickness, color, alpha)`

**Returns:** `self`

|Name       |Datatype|Purpose                       |
|-----------|--------|------------------------------|
|`thickness`|number  |Width of the border, in pixels|
|`color`    |[24-bit color](https://docs2.yoyogames.com/source/_build/3_scripting/4_gml_reference/drawing/colour/index.html)|Color of the border           |
|`alpha`    |number  |Alpha of the border           |

&nbsp;

### `.Border4(thickness, color1, alpha1, color2, alpha2, color3, alpha3, color4, alpha4)`

**Returns:** `self`

|Name       |Datatype|Purpose                         |
|-----------|--------|--------------------------------|
|`thickness`|number  |Width of the border, in pixels  |
|`color1`   |[24-bit color](https://docs2.yoyogames.com/source/_build/3_scripting/4_gml_reference/drawing/colour/index.html)|Color at the top-left corner    |
|`alpha1`   |number  |Alpha at the top-left corner    |
|`color2`   |[24-bit color](https://docs2.yoyogames.com/source/_build/3_scripting/4_gml_reference/drawing/colour/index.html)|Color at the top-right corner   |
|`alpha2`   |number  |Alpha at the top-right corner   |
|`color3`   |[24-bit color](https://docs2.yoyogames.com/source/_build/3_scripting/4_gml_reference/drawing/colour/index.html)|Color at the bottom-left corner |
|`alpha3`   |number  |Alpha at the bottom-left corner |
|`color4`   |[24-bit color](https://docs2.yoyogames.com/source/_build/3_scripting/4_gml_reference/drawing/colour/index.html)|Color at the bottom-right corner|
|`alpha4`   |number  |Alpha at the bottom-right corner|

&nbsp;

### `.Rounding(radius)`

**Returns:** `self`

|Name    |Datatype|Purpose                                                                                             |
|--------|--------|----------------------------------------------------------------------------------------------------|
|`radius`|number  |Radius of the rounding on corners, in pixels. A value equal to or less than `0` removes all rounding|