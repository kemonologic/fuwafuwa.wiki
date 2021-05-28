`timer_get_numfinished(timer)`

**Returns:** (real) How many times the timer has finished.

|Argument |Type    |Name   |Desc   |
|-------- |----    |----   |-------|
|0        | map    |timer  | The timer to check.       |

Returns how many times the timer has finished. For non-repeating timers, this will for obvious reasons either be 0 or 1, but for repeating timers, this value will go up every time the timer repeats. This value is not reset when a timer is restarted.