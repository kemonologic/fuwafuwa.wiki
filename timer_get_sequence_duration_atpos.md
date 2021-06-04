`timer_get_sequence_duration_atpos(timer, nodePos)`

**Returns:** (real) The duration of the node at position `nodePos` in the timer sequence, in the timer's units. 

|Argument |Type    |Name   |Desc   |
|-------- |----    |----   |-------|
|0        | map    |timer  | The timer to check.       |
|1        | real   |nodePos| The position to check, starting at zero.       |

Returns the duration of the node at position `nodePos` in the timer sequence, in the timer's units. If the position is invalid, returns `_FUWA_EXIT_FAILURE`.  

For example, if you made a timer with `timer_create([500,1000])`, `nodePos` set to `0` would return `500`, and `nodePos` set to `1` would return `1000`. 