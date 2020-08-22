### `form_triangle(x1, y1, x2, y2, x3, y3)`

**Returns:** Triangle struct

|Argument|Name|Purpose                          |
|--------|----|---------------------------------|
|0       |`x1`|x-coordinate of the first corner |
|1       |`y1`|y-coordinate of the first corner |
|2       |`x2`|x-coordinate of the second corner|
|3       |`y2`|y-coordinate of the second corner|
|4       |`x3`|x-coordinate of the third corner |
|5       |`y3`|y-coordinate of the third corner |

*Unless you are using [batching](Functions-(Batching)), a Form shape will only draw when you call the [`.draw()`](https://github.com/JujuAdams/Form/wiki/form_line#draw) method.*

&nbsp;

Triangles have the following methods:

&nbsp;

### `.draw()`

|Argument|Name|Purpose|
|--------|----|-------|
|None    |    |       |

&nbsp;

### `.blend(color, alpha)`

|Argument|Name   |Purpose                    |
|--------|-------|---------------------------|
|0       |`color`|Color of the triangle      |
|1       |`alpha`|Alpha value of the triangle|

&nbsp;

### `.blend3(color1, alpha1, color2, alpha2, color3, alpha3)`

|Argument|Name    |Purpose                   |
|--------|--------|--------------------------|
|0       |`color1`|Color at the first corner |
|1       |`alpha1`|Alpha at the first corner |
|2       |`color2`|Color at the second corner|
|3       |`alpha2`|Alpha at the second corner|
|4       |`color3`|Color at the third corner |
|5       |`alpha3`|Alpha at the third corner |

&nbsp;

### `.border(thickness, color, alpha)`

|Argument|Name       |Purpose                       |
|--------|-----------|------------------------------|
|0       |`thickness`|Width of the border, in pixels|
|1       |`color`    |Color of the border           |
|2       |`alpha`    |Alpha of the border           |

&nbsp;

### `.rounding(radius)`

|Argument|Name    |Purpose                                                                                             |
|--------|--------|----------------------------------------------------------------------------------------------------|
|0       |`radius`|Radius of the rounding on corners, in pixels. A value equal to or less than `0` removes all rounding|