`timer_set_pingpong(timer, repeat)`

**Returns:** (none)

|Argument |Type    |Name   |Desc   |
|-------- |----    |----   |-------|
|0        | map    |timer  | The timer to modify.       |
|1        | enum   |pingpongType | The desired pingpong type for the timer.       |

Sets a timer's pingpong type. Pingpong is intended for repeating timers (or those which have been completed and restarted), and allows a timer to invert the values returned by [```timer_get_raw```](https://github.com/kemonologic/fuwafuwa/wiki/timer_get_raw) and [```timer_get_ease```](https://github.com/kemonologic/fuwafuwa/wiki/timer_get_ease) every other time the timer has completed, going from 1 to 0 instead of 0 to 1. 

This is useful for situations like opening and closing dialogue boxes, moving a GUI element on and then off the screen, etc, where a symmetrical action is necessary.

The available modes are shown below.

|Name                                  |Desc   |
|--------                              |-------|
|```pingpongtype.none```               |Normal behavior      |
|```pingpongtype.invertOnEven```       |Start inverted, normal, then invert again      |
|```pingpongtype.invertOnOdd```        |Start normal, invert, then normal again      |