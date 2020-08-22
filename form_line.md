### `form_line(x1, y1, x2, y2)`

**Returns:** Line struct

|Argument|Name|Purpose           |
|--------|----|------------------|
|0       |`x1`|Start x-coordinate|
|1       |`y1`|Start y-coordinate|
|2       |`x2`|End x-coordinate  |
|3       |`y2`|End y-coordinate  |

*Unless you are using [batching](Functions-(Batching)), a Form shape **will not draw unless you call the [`.draw()`](https://github.com/JujuAdams/Form/wiki/form_line#draw) method**.*

&nbsp;

Lines have the following methods:

&nbsp;

### `.draw()`

|Argument|Name|Purpose|
|--------|----|-------|
|None    |    |       |

&nbsp;

### `.blend(color, alpha)`

|Argument|Name   |Purpose                |
|--------|-------|-----------------------|
|0       |`color`|Color of the line      |
|1       |`alpha`|Alpha value of the line|

&nbsp;

### `.blend2(color1, alpha1, color2, alpha2)`

|Argument|Name    |Purpose                             |
|--------|--------|------------------------------------|
|0       |`color1`|Color at the start of the line      |
|1       |`alpha1`|Alpha value at the start of the line|
|2       |`color2`|Color at the start of the line      |
|3       |`alpha2`|Alpha value at the start of the line|

&nbsp;

### `.thickness(pixels)`

|Argument|Name    |Purpose                |
|--------|--------|-----------------------|
|0       |`pixels`|Width of the line      |

&nbsp;

### `.cap(type)`

|Argument|Name  |Purpose                                                              |
|--------|------|---------------------------------------------------------------------|
|0       |`type`|Cap type, either `FORM_CAP.NONE`, `FORM_CAP.SQUARE`, or `FORM_CAP.ROUND`|