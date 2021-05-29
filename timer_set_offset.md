```timer_set_offset(timer, offset)```

**Returns:** (none)

|Argument |Type    |Name   |Desc   |
|-------- |----    |----   |-------|
|0        | map    |timer  | The timer to offset.       |
|1        | real   |offset | Amount (in timer's units) to offset the timer by.       |

This function pushes a timer's start time forward by the amount specified in `offset`, using the timer's units, but does not modify the end time. For example, if a timer was created at frame 0 with a duration of 500 frames, offsetting the timer by 200 frames would cause it to start at frame 200 and end at frame 500.
