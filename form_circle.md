### `form_rectange(left, top, right,  bottom)`

**Returns:** Circle struct

|Argument|Name    |Purpose                            |
|--------|--------|-----------------------------------|
|0       |`x`     |x-coordinate of the circle's center|
|1       |`y`     |y-coordinate of the circle's center|
|2       |`radius`|Radius of the circle, in pixels    |

*Unless you are using [batching](Functions-(Batching)), a Form shape will only draw when you call the [`.draw()`](https://github.com/JujuAdams/Form/wiki/form_line#draw) method.*

&nbsp;

Circles have the following methods:

&nbsp;

### `.draw()`

|Argument|Name|Purpose|
|--------|----|-------|
|None    |    |       |

&nbsp;

### `.blend(color, alpha)`

|Argument|Name   |Purpose                  |
|--------|-------|-------------------------|
|0       |`color`|Color of the Circle      |
|1       |`alpha`|Alpha value of the circle|

&nbsp;

### `.blend2(color1, alpha1, color2, alpha2)`

|Argument|Name    |Purpose                          |
|--------|--------|---------------------------------|
|0       |`color1`|Color at the center of the circle|
|1       |`alpha1`|Alpha at the center of the circle|
|2       |`color2`|Color at the edge of the circle  |
|3       |`alpha2`|Alpha at the edge of the circle  |

&nbsp;

### `.ring(thickness)`

|Argument|Name       |Purpose                     |
|--------|-----------|----------------------------|
|0       |`thickness`|Width of the ring, in pixels|

&nbsp;

### `.border(thickness, color, alpha)`

|Argument|Name       |Purpose                       |
|--------|-----------|------------------------------|
|0       |`thickness`|Width of the border, in pixels|
|1       |`color`    |Color of the border           |
|2       |`alpha`    |Alpha of the border           |

&nbsp;

### `.segment(startAngle, endAngle)`

|Argument|Name        |Purpose                                      |
|--------|------------|---------------------------------------------|
|0       |`startAngle`|Start angle of the circle segment, in degrees|
|0       |`endAngle`  |End angle of the circle segment, in degrees  |