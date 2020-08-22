### `form_polyline(pointArray)`

**Returns:** Polyline struct

|Argument|Name        |Purpose                                                 |
|--------|------------|--------------------------------------------------------|
|0       |`pointArray`|Array of x/y coordinate pairs for points on the polyline|

*Unless you are using [batching](Functions-(Batching)), a Form shape will only draw when you call the [`.draw()`](https://github.com/JujuAdams/Form/wiki/form_line#draw) method.*

&nbsp;

Polylines have the following methods:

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

### `.blend_ext(blendArray)`

|Argument|Name        |Purpose                                                           |
|--------|------------|------------------------------------------------------------------|
|0       |`pointArray`|Array of color/alpha pairs corresponding to points on the polyline|

&nbsp;

### `.thickness(pixels)`

|Argument|Name    |Purpose                |
|--------|--------|-----------------------|
|0       |`pixels`|Width of the line      |

&nbsp;

### `.cap(type)`

|Argument|Name  |Purpose                                                                                 |
|--------|------|----------------------------------------------------------------------------------------|
|0       |`type`|Cap type, either `FORM_CAP.NONE`, `FORM_CAP.SQUARE`, `FORM_CAP.ROUND`, `FORM_CAP.CLOSED`|

&nbsp;

### `.join(type)`

|Argument|Name  |Purpose                                                                                      |
|--------|------|---------------------------------------------------------------------------------------------|
|0       |`type`|Join type, either `FORM_JOIN.NONE`, `FORM_JOIN.MITER`, `FORM_JOIN.BEVEL` or `FORM_JOIN.ROUND`|