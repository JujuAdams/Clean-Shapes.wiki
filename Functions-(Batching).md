### `clean_batch_begin()`

**Returns:** N/A (`undefined`)

|Argument|Name|Purpose|
|--------|----|-------|
|None    |    |       |

Starts a Clean Shapes batch. [Shapes](Function-Index#shapes) defined inside a batch won't be drawn until [`form_batch_end()`](Functions-(Batching)#form_batch_end) is called.

&nbsp;

&nbsp;

### `clean_batch_end()`

**Returns:** N/A (`undefined`)

|Argument|Name|Purpose|
|--------|----|-------|
|None    |    |       |

Ends a batch started by [`form_batch_begin()`](Functions-(Batching)#form_batch_begin), drawing the [shapes](Function-Index#shapes) that were defined.