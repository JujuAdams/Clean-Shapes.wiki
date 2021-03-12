### `CleanTransformOriginSet(x, y)`

**Returns:** N/A (`undefined`)

|Name|Datatype|Purpose                                             |
|----|--------|----------------------------------------------------|
|`x` |number  |x-coordinate of the origin for shapes, in worldspace|
|`y` |number  |y-coordinate of the origin for shapes, in worldspace|

&nbsp;

&nbsp;

### `CleanTransformOriginGet()`

**Returns:** 2-element array, the origin for shapes

|Name|Datatype|Purpose|
|----|--------|-------|
|None|        |       |

&nbsp;

&nbsp;

### `CleanTransformAddMove(xOffset, yOffset)`

**Returns:** N/A (`undefined`)

|Name     |Datatype|Purpose                |
|---------|--------|-----------------------|
|`xOffset`|number  |x-offset to move shapes|
|`yOffset`|number  |y-offset to move shapes|

&nbsp;

&nbsp;

### `CleanTransformAddRotate(angle)`

**Returns:** N/A (`undefined`)

|Name   |Datatype|Purpose                      |
|-------|--------|-----------------------------|
|`angle`|number  |Angle of rotation, in degrees|

&nbsp;

&nbsp;

### `CleanTransformAddScale(xScale, yScale)`

**Returns:** N/A (`undefined`)

|Name    |Datatype|Purpose                                 |
|--------|--------|----------------------------------------|
|`xScale`|number  |Scaling factor for shapes, in the x-axis|
|`yScale`|number  |Scaling factor for shapes, in the y-axis|

&nbsp;

&nbsp;

### `CleanTransformAddSkew(xFactor, yFactor)`

**Returns:** N/A (`undefined`)

|Name     |Datatype|Purpose                  |
|---------|--------|-------------------------|
|`xFactor`|number  |Skew factor in the x-axis|
|`yFactor`|number  |Skew factor in the y-axis|

&nbsp;

&nbsp;

### `CleanTransformReset()`

**Returns:** N/A (`undefined`)

|Name|Datatype|Purpose|
|----|--------|-------|
|None|        |       |

Resets the transform for shapes. This also resets the origin to `(0, 0)`.