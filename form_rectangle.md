### `form_rectange(left, top, right,  bottom)`

**Returns:** Rectangle struct

|Argument|Name    |Purpose                                |
|--------|--------|---------------------------------------|
|0       |`left`  |x-coordinate of the top-left corner    |
|1       |`top`   |y-coordinate of the top-left corner    |
|2       |`right` |x-coordinate of the bottom-right corner|
|3       |`bottom`|y-coordinate of the bottom-right corner|

*Unless you are using [batching](Functions-(Batching)), a Form shape will only draw when you call the [`.draw()`](https://github.com/JujuAdams/Form/wiki/form_line#draw) method.*

&nbsp;

Rectangles have the following methods:

&nbsp;

### `.draw()`

|Argument|Name|Purpose|
|--------|----|-------|
|None    |    |       |

&nbsp;

### `.blend(color, alpha)`

|Argument|Name   |Purpose                     |
|--------|-------|----------------------------|
|0       |`color`|Color of the rectangle      |
|1       |`alpha`|Alpha value of the rectangle|

&nbsp;

### `.blend4(color1, alpha1, color2, alpha2, color3, alpha3, color4, alpha4)`

|Argument|Name    |Purpose                         |
|--------|--------|--------------------------------|
|0       |`color1`|Color at the top-left corner    |
|1       |`alpha1`|Alpha at the top-left corner    |
|2       |`color2`|Color at the top-right corner   |
|3       |`alpha2`|Alpha at the top-right corner   |
|4       |`color3`|Color at the bottom-left corner |
|5       |`alpha3`|Alpha at the bottom-left corner |
|6       |`color4`|Color at the bottom-right corner|
|7       |`alpha4`|Alpha at the bottom-right corner|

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