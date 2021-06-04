`timer_check_sequence(timer)`

**Returns:** (bool) Whether the timer sequence has completed or not.

|Argument |Type    |Name   |Desc   |
|-------- |----    |----   |-------|
|0        | map    |timer  | The timer to check.       |

Returns whether or not the timer sequence has completed or not.

This will fire for one frame every time a sequence is completed. 

A timer sequence is considered completed on the frame the last node is completed (e.g. `timer_check` would also return `true` that frame). 

Note that repeating timers will restart the last node once the sequence is completed and so will continue to return true every time the node is completed, until additional nodes are appended to the sequence.