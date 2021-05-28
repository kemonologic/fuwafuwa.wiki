`timer_get_elapsed(timer)`

**Returns:** (real) Time elapsed since the start of the timer, in the timer's units.

|Argument |Type    |Name   |Desc   |
|-------- |----    |----   |-------|
|0        | map    |timer  | The timer to check.       |

Returns time elapsed since the start of the timer, in the timer's units. Please note that a timer's start time is reset every time a timer is restarted, unpaused, or repeats, so in those cases the time elapsed is the time since those events occurred.