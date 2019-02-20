### Types
As much as possible, the user should be informed on what type of data (i.e. _string_, _number_, _Enumerator_, etc.) is expected either to be returned, or to be provided.

### Buffer names
A buffer variable should be referred to as "bufferVar". The default buffers should be referred to simply as "defbuffer1" and "defbuffer2" without any special formatting.

Some commands refer to "bufferName", this indicates that the argument is a _string_ containing the name of a buffer. This is different from "bufferVar" which is a buffer object.

### Function return values
When referenced in descriptive documentation, a function’s return value should be listed in code and described in italics. For example: "Returns `foo` where _foo_ is bar".