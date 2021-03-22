[[sampleLine.png]]

&nbsp;

### `CleanLine(x1, y1, x2, y2)`

**Returns:** Line struct

|Name|Datatype|Purpose           |
|----|--------|------------------|
|`x1`|number  |Start x-coordinate|
|`y1`|number  |Start y-coordinate|
|`x2`|number  |End x-coordinate  |
|`y2`|number  |End y-coordinate  |

**N.B.** A shape will only draw when you call the [`.Draw()`](CleanLine#Draw) method.

&nbsp;

Lines structs have the following methods:

&nbsp;

### `.Draw()`

**Returns:** N/A (`undefined`)

|Name|Datatype|Purpose|
|----|--------|-------|
|None|        |       |

&nbsp;

### `.Blend(color, alpha)`

**Returns:** `self`

|Name   |Datatype|Purpose                |
|-------|--------|-----------------------|
|`color`|[24-bit color](https://docs2.yoyogames.com/source/_build/3_scripting/4_gml_reference/drawing/colour/index.html)|Color of the line      |
|`alpha`|number  |Alpha value of the line|

&nbsp;

### `.Blend2(color1, alpha1, color2, alpha2)`

**Returns:** `self`

|Name    |Datatype|Purpose                             |
|--------|--------|------------------------------------|
|`color1`|[24-bit color](https://docs2.yoyogames.com/source/_build/3_scripting/4_gml_reference/drawing/colour/index.html)|Color of the start of the line      |
|`alpha1`|number  |Alpha value of the start of the line|
|`color2`|[24-bit color](https://docs2.yoyogames.com/source/_build/3_scripting/4_gml_reference/drawing/colour/index.html)|Color of the end of the line        |
|`alpha2`|number  |Alpha value of the end of the line  |

&nbsp;

### `.Thickness(pixels)`

**Returns:** `self`

|Name    |Datatype|Purpose                |
|--------|--------|-----------------------|
|`pixels`|number  |Width of the line      |

&nbsp;

### `.Cap(startType, endType)`

**Returns:** `self`

|Name       |Datatype|Purpose                                                                      |
|-----------|--------|-----------------------------------------------------------------------------|
|`startType`|string  |Cap type for the start of the line, either `"none"`, `"square"`, or `"round"`|
|`endType`  |string  |Cap type for the end of the line, either `"none"`, `"square"`, or `"round"`  |