```timer_set_shift(timer, shift)```

**Returns:** (none)

|Argument |Type    |Name   |Desc   |
|-------- |----    |----   |-------|
|0        | map    |timer  | The timer to modify.       |
|1        | real   |shift  | Amount (in timer's units) to shift the timer by.       |

This function shifts both a timer's start time and end time forward by the amount specified in `shift`, using the timer's units. For example, if a timer was created at frame 0 with a duration of 500 frames, shifting the timer by 200 frames would cause it to start at frame 200 and end at frame 700, preserving the total duration.