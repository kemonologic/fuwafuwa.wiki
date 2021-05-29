`timer_check(timer)`

**Returns:** (bool) Whether the timer has completed or not.

|Argument |Type    |Name   |Desc   |
|-------- |----    |----   |-------|
|0        | map    |timer  | The timer to check.       |

Returns whether or not the timer has completed or not. While fuwafuwa has a lot of functionality, the goal was to create a timer system where only one line was necessary to both create or check a timer, and this does the latter.