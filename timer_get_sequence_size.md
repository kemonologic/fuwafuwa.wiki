`timer_get_sequence_size(timer)`

**Returns:** (real) The number of nodes in the timer sequence.

|Argument |Type    |Name   |Desc   |
|-------- |----    |----   |-------|
|0        | map    |timer  | The timer to check.       |

Returns the number of nodes are in the timer sequence (e.g. a timer created with `timer_create(500)` would return 1, `timer_create([500,1000])` would return 2, etc).