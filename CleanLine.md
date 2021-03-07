### `CleanLine(x1, y1, x2, y2)`

**Returns:** Line struct

|Argument|Name|Purpose           |
|--------|----|------------------|
|0       |`x1`|Start x-coordinate|
|1       |`y1`|Start y-coordinate|
|2       |`x2`|End x-coordinate  |
|3       |`y2`|End y-coordinate  |

**N.B.** A shape will only draw when you call the [`.Draw()`](CleanLine#Draw) method.

&nbsp;

Lines have the following methods:

&nbsp;

### `.Draw()`

|Argument|Name|Purpose|
|--------|----|-------|
|None    |    |       |

&nbsp;

### `.Blend(color, alpha)`

|Argument|Name   |Purpose                |
|--------|-------|-----------------------|
|0       |`color`|Color of the line      |
|1       |`alpha`|Alpha value of the line|

&nbsp;

### `.Blend2(color1, alpha1, color2, alpha2)`

|Argument|Nam e   |Purpose                             |
|--------|--------|------------------------------------|
|0       |`color1`|Color of the start of the line      |
|1       |`alpha1`|Alpha value of the start of the line|
|2       |`color2`|Color of the end of the line        |
|3       |`alpha2`|Alpha value of the end of the line  |

&nbsp;

### `.Thickness(pixels)`

|Argument|Name    |Purpose                |
|--------|--------|-----------------------|
|0       |`pixels`|Width of the line      |

&nbsp;

### `.Cap(startType, endType)`

|Argument|Name       |Purpose                                                                      |
|--------|-----------|-----------------------------------------------------------------------------|
|0       |`startType`|Cap type for the start of the line, either `"none"`, `"square"`, or `"round"`|
|1       |`endType`  |Cap type for the end of the line, either `"none"`, `"square"`, or `"round"`  |