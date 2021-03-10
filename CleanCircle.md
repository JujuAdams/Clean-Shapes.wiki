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

|Argument|Name|Purpose|
|--------|----|-------|
|None    |    |       |

&nbsp;

### `.Blend(color, alpha)`

|Argument|Name   |Purpose                  |
|--------|-------|-------------------------|
|0       |`color`|Color of the Circle      |
|1       |`alpha`|Alpha value of the circle|

&nbsp;

### `.BlendRadial(colorInner, alphaInner, colorOuter, alphaOuter)`

|Argument|Name        |Purpose                        |
|--------|------------|-------------------------------|
|0       |`colorInner`|Inner color of the Circle      |
|1       |`alphaInner`|Inner alpha value of the circle|
|2       |`colorOuter`|Outer color of the Circle      |
|3       |`alphaOuter`|Outer alpha value of the circle|

&nbsp;

### `.Border(thickness, color, alpha)`

|Argument|Name       |Purpose                       |
|--------|-----------|------------------------------|
|0       |`thickness`|Width of the border, in pixels|
|1       |`color`    |Color of the border           |
|2       |`alpha`    |Alpha of the border           |