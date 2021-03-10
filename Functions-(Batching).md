### `CleanBatchBegin()`

**Returns:** N/A (`undefined`)

|Argument|Name|Purpose|
|--------|----|-------|
|None    |    |       |

Starts a Clean Shapes batch. [Shapes](Function-Index#shapes) defined inside a batch won't be drawn until [`CleanBatchEndDraw()`](Functions-(Batching)#CleanBatchEndDraw) is called.

&nbsp;

&nbsp;

### `CleanBatchEndDraw()`

**Returns:** N/A (`undefined`)

|Argument|Name|Purpose|
|--------|----|-------|
|None    |    |       |

Ends a batch started by [`CleanBatchBegin()`](Functions-(Batching)#CleanBatchBegin), drawing the [shapes](Function-Index#shapes) that were defined.

&nbsp;

&nbsp;

### `CleanBatchEndReturnVertexBuffer()`

**Returns:** Integer, a vertex buffer index

|Argument|Name|Purpose|
|--------|----|-------|
|None    |    |       |

Ends a batch started by [`CleanBatchBegin()`](Functions-(Batching)#CleanBatchBegin) but instead of immediately drawing the batch, this function returns a vertex buffer that you can draw yourself at a later time using [`CleanBatchDrawVertexBuffer()`](Functions-(Batching)#cleanbatchdrawvertexbuffervertexbuffer-destroyvertexbuffer). Because this function returns a vertex buffer you will need to destroy that vertex buffer yourself when you no longer need it.

&nbsp;

&nbsp;

### `CleanBatchDrawVertexBuffer(vertexBuffer, [destroyVertexBuffer])`

**Returns:** N/A (`undefined`)

|Argument|Name                   |Purpose                                                                   |
|--------|-----------------------|--------------------------------------------------------------------------|
|0       |`vertexBuffer`         |Vertex buffer to be drawn                                                 |
|[1]     |`[destroyVertexBuffer]`|Whether to destroy the vertex buffer after it's drawn. Defaults to `false`|

Draws a vertex buffer created by [`CleanBatchEndReturnVertexBuffer()`](Functions-(Batching)#cleanbatchendreturnvertexbuffer).