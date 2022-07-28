`timer_unpause(timer)`

**Returns:** (none)

|Argument |Type    |Name   |Desc   |
|-------- |----    |----   |-------|
|0        | map    |timer  | The timer to modify.       |

Resumes a previously paused or stopped timer. **The end time will be adjusted to preserve the total duration of the timer**. For example, a timer set for 5 seconds and run for 2.5 seconds before pausing will run for another 2.5 seconds after being resumed.