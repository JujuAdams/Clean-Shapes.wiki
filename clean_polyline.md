### `clean_polyline(pointArray)`

**Returns:** Polyline struct

|Argument|Name        |Purpose                                                                  |
|--------|------------|-------------------------------------------------------------------------|
|0       |`pointArray`|Array of x/y coordinate pairs for points on the polyline, as a line strip|

*Unless you are using [batching](Functions-(Batching)), a shape will only draw when you call the [`.draw()`](clean_polyline#draw) method.*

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

### `.cap(startType, endType)`

|Argument|Name       |Purpose                                                                                  |
|--------|-----------|-----------------------------------------------------------------------------------------|
|0       |`startType`|Cap type for the start of the line, either `"none"`, `"square"`, `"round"`, or `"closed"`|
|1       |`endType`  |Cap type for the end of the line, either `"none"`, `"square"`, `"round"`, or `"closed"`  |

If either cap type is `"closed"` then the polyline will be a closed loop with no caps.

&nbsp;

### `.join(type)`

|Argument|Name  |Purpose                                                                                      |
|--------|------|---------------------------------------------------------------------------------------------|
|0       |`type`|Join type, either `"none"`, `"miter"`, `"bevel"`, or `"round"`|