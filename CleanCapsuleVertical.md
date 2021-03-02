### `CleanCapsuleVertical(left, top, right, bottom, include)`

**Returns:** Vertical capsule struct

|Argument|Name     |Purpose                                |
|--------|---------|---------------------------------------|
|0       |`left`   |x-coordinate of the top-left corner    |
|1       |`top`    |y-coordinate of the top-left corner    |
|2       |`right`  |x-coordinate of the bottom-right corner|
|3       |`bottom` |y-coordinate of the bottom-right corner|
|4       |`include`|Set to `true` to place the rounded edge of the capsule within the given bounding box. Set to `false` to place the rounded edge outside the bounding box|

*Unless you are using [batching](Functions-(Batching)), a shape will only draw when you call the [`.Draw()`](CleanCapsuleVertical#Draw) method.*

&nbsp;

Vertical capsules have the following methods:

&nbsp;

### `.Draw()`

|Argument|Name|Purpose|
|--------|----|-------|
|None    |    |       |

&nbsp;

### `.Blend(color, alpha)`

|Argument|Name   |Purpose                   |
|--------|-------|--------------------------|
|0       |`color`|Color of the capsule      |
|1       |`alpha`|Alpha value of the capsule|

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