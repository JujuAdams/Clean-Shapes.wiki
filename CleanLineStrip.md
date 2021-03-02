### `CleanLineStrip(pointArray)`

**Returns:** Polyline struct

|Argument|Name        |Purpose                                                                  |
|--------|------------|-------------------------------------------------------------------------|
|0       |`pointArray`|Array of x/y coordinate pairs for points on the polyline, as a line strip|

*Unless you are using [batching](Functions-(Batching)), a shape will only draw when you call the [`.Draw()`](CleanLineStrip#Draw) method.*

&nbsp;

Polylines have the following methods:

&nbsp;

### `.Draw()`

|Argument|Name|Purpose|
|--------|----|-------|
|None    |    |       |

&nbsp;

### `.Blend(color, alpha)`

|Argument|Name   |Purpose                |
|--------|-------|-----------------------|
|0       |`color`|Color of the line      |
|1       |`alpha`|Alpha value of the line|

&nbsp;

### `.Thickness(pixels)`

|Argument|Name    |Purpose                |
|--------|--------|-----------------------|
|0       |`pixels`|Width of the line      |

&nbsp;

### `.Cap(startType, endType)`

|Argument|Name       |Purpose                                                                                  |
|--------|-----------|-----------------------------------------------------------------------------------------|
|0       |`startType`|Cap type for the start of the line, either `"none"`, `"square"`, `"round"`, or `"closed"`|
|1       |`endType`  |Cap type for the end of the line, either `"none"`, `"square"`, `"round"`, or `"closed"`  |

If either cap type is `"closed"` then the polyline will be a closed loop with no caps.

&nbsp;

### `.Join(type)`

|Argument|Name  |Purpose                                                                                      |
|--------|------|---------------------------------------------------------------------------------------------|
|0       |`type`|Join type, either `"none"`, `"miter"`, `"bevel"`, or `"round"`|