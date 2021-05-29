`timer_create(time, [unit], [autoDestroy])`

**Returns:** (map) A reference to the new timer.

|Argument |Type    |Name   |Desc   |
|-------- |----    |----   |-------|
|0        | real   |time  | How long to set the timer for.       |
|1        | enum*   |unit  | The unit to use for the timer (default: `time.ms`)       |
|1        | bool*   |autoDestroy  | Whether to automatically destroy the timer. (default: `false`)       |

Sets a timer and returns a reference to it. By default, the timer will use milliseconds (`time.ms`), but it's suggested to pass in one of the units shown in the table below. 

`autoDestroy` will set the timer to be automatically destroyed once the instance that created the timer is destroyed. This is especially useful for cases in which you have a variable or large number of timers to set., but it is _slightly _ faster to manually destroy timers with [`timer_destroy`](https://github.com/kemonologic/fuwafuwa/wiki/timer_destroy) instead. Also, once an instance has created at least one `autoDestroy` timer, additional `autoDestroy` timers has no performance penalty, so feel free to set as many as you'd like.