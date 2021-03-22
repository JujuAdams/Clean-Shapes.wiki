[[sampleNgon.png]]

&nbsp;

### `CleanNgon(x, y, radius, sides)`

**Returns:** N-gon struct

|Name    |Datatype|Purpose                                            |
|--------|--------|---------------------------------------------------|
|`x`     |number  |x-coordinate of the n-gon's center                 |
|`y`     |number  |y-coordinate of the n-gon's center                 |
|`radius`|number  |Radius of the n-gon, in pixels                     |
|`sides` |integer |Number of sides for the n-gon. Must be 3 or greater|

N-gons are drawn as regular polygons.

**N.B.** A shape will only draw when you call the [`.Draw()`](CleanNgon#Draw) method.

&nbsp;

N-gon structs have the following methods:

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

### `.Star(factor)`

**Returns:** `self`

|Name    |Datatype|Purpose                                                                                                                   |
|--------|--------|--------------------------------------------------------------------------------------------------------------------------|
|`factor`|number  |"Star factor", a number between `0.0` and `1.0` that describes the ratio of the outer radius of a star to its inner radius|

&nbsp;

### `.Rotate(angle)`

**Returns:** `self`

|Name   |Datatype|Purpose                                                             |
|-------|--------|--------------------------------------------------------------------|
|`angle`|number  |Rotation angle of the shape, around its geometric centre, in degrees|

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