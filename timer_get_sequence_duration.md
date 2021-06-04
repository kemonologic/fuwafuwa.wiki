`timer_get_sequence_duration(timer)`

**Returns:** (real) The total duration of the timer sequence, in the timer's units.

|Argument |Type    |Name   |Desc   |
|-------- |----    |----   |-------|
|0        | map    |timer  | The timer to check.       |

Returns the total duration of the timer sequence in the timer's units. For example, if you made a timer with `timer_create([500,1000]`, this function would return `1500`'.