`timer_get_end(timer)`

**Returns:** (real) The end time of the timer, in the timer's units.

|Argument |Type    |Name   |Desc   |
|-------- |----    |----   |-------|
|0        | map    |timer  | The timer to check.       |

Returns the end time of the timer on the internal clock, in the timer's units. fuwafuwa tracks microseconds and frames since the game begins, and this returns the point on that clock at which the timer will end. For example, if the game was 1000 frames in when you set a timer, the timer's unit is `frames`, and the duration was 250, this function would return 1250.

Please note that a timer's end time is reset every time it's restarted, unpaused, or repeats: as a result, in those cases this function will not return the "original" end time, but instead the time at which the last of those events occurred added to the new duration of the timer.