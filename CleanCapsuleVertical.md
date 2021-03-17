[[sampleCapsuleVertical.png]]

&nbsp;

### `CleanCapsuleVertical(left, top, right, bottom, include)`

**Returns:** Rectangle struct

|Name     |Datatype|Purpose                                |
|---------|--------|---------------------------------------|
|`left`   |number  |x-coordinate of the top-left corner    |
|`top`    |number  |y-coordinate of the top-left corner    |
|`right`  |number  |x-coordinate of the bottom-right corner|
|`bottom` |number  |y-coordinate of the bottom-right corner|
|`include`|boolean |Set to `true` to place the rounded edge of the capsule within the given bounding box. Set to `false` to place the rounded edge outside the bounding box|

Vertical capsules are implemented as a wrapper for Clean Shapes' [rectangle shape](CleanRectangle). Please see the [`CleanRectangle()` documentation](CleanRectangle) for methods available to vertical capsules.

**N.B.** A shape will only draw when you call the [`.Draw()`](CleanRectangle#Draw) method.