### `CleanBatchBegin()`

**Returns:** N/A (`undefined`)

|Argument|Name|Purpose|
|--------|----|-------|
|None    |    |       |

Starts a Clean Shapes batch. [Shapes](Function-Index#shapes) defined inside a batch won't be drawn until [`CleanBatchEnd()`](Functions-(Batching)#CleanBatchEnd) is called.

&nbsp;

&nbsp;

### `CleanBatchEnd()`

**Returns:** N/A (`undefined`)

|Argument|Name|Purpose|
|--------|----|-------|
|None    |    |       |

Ends a batch started by [`CleanBatchBegin()`](Functions-(Batching)#CleanBatchBegin), drawing the [shapes](Function-Index#shapes) that were defined.