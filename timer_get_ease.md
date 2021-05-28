`timer_get_ease(timer)`

**Returns:** (real) Progression of the timer (generally 0-1) according to the set easing function

|Argument |Type    |Name   |Desc   |
|-------- |----    |----   |-------|
|0        | map    |timer  | The timer to check.       |

Returns the normalized (0-1) progress of the timer with the set easing function applied. This is also generally from 0 to 1, but some easing functions may return a value below 0 or above 1.