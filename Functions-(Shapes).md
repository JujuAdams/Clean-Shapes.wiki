### `form_line(x1, y1, x2, y2)`

**Returns:** Line struct

|Argument|Name|Purpose           |
|--------|----|------------------|
|0       |`x1`|Start x-coordinate|
|1       |`y1`|Start y-coordinate|
|2       |`x2`|End x-coordinate  |
|3       |`y2`|End y-coordinate  |

Lines have the following methods:

**`.draw()`**

|Argument|Name|Purpose|
|--------|----|-------|
|None    |    |       |

**`.blend(color, alpha)`**

|Argument|Name   |Purpose                |
|--------|-------|-----------------------|
|0       |`color`|Color of the line      |
|1       |`alpha`|Alpha value of the line|

**`.blend2(color1, alpha1, color2, alpha2)`**

|Argument|Name    |Purpose                             |
|--------|--------|------------------------------------|
|0       |`color1`|Color at the start of the line      |
|1       |`alpha1`|Alpha value at the start of the line|
|2       |`color2`|Color at the start of the line      |
|3       |`alpha2`|Alpha value at the start of the line|

**`.thickness(pixels)`**

**`.cap(type)`**

&nbsp;

&nbsp;