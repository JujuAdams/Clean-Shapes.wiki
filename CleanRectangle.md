### `CleanRectangle(left, top, right, bottom)`

**Returns:** Rectangle struct

|Argument|Name    |Purpose                                |
|--------|--------|---------------------------------------|
|0       |`left`  |x-coordinate of the top-left corner    |
|1       |`top`   |y-coordinate of the top-left corner    |
|2       |`right` |x-coordinate of the bottom-right corner|
|3       |`bottom`|y-coordinate of the bottom-right corner|

**N.B.** A shape will only draw when you call the [`.Draw()`](CleanRectangle#Draw) method.

&nbsp;

Rectangles have the following methods:

&nbsp;

### `.Draw()`

|Argument|Name|Purpose|
|--------|----|-------|
|None    |    |       |

&nbsp;

### `.Blend(color, alpha)`

|Argument|Name   |Purpose                     |
|--------|-------|----------------------------|
|0       |`color`|Color of the rectangle      |
|1       |`alpha`|Alpha value of the rectangle|

&nbsp;

### `.Blend4(color1, alpha1, color2, alpha2, color3, alpha3, color4, alpha4)`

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

### `.Rotate(angle)`

|Name   |Datatype|Purpose                                                                 |
|-------|--------|------------------------------------------------------------------------|
|`angle`|number  |Rotation angle of the rectangle, around its geometric centre, in degrees|

&nbsp;

### `.Border(thickness, color, alpha)`

|Argument|Name       |Purpose                       |
|--------|-----------|------------------------------|
|0       |`thickness`|Width of the border, in pixels|
|1       |`color`    |Color of the border           |
|2       |`alpha`    |Alpha of the border           |

&nbsp;

### `.Rounding(radius)`

|Argument|Name    |Purpose                                                                                             |
|--------|--------|----------------------------------------------------------------------------------------------------|
|0       |`radius`|Radius of the rounding on corners, in pixels. A value equal to or less than `0` removes all rounding|