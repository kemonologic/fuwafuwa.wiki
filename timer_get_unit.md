`timer_get_unit(timer)`

**Returns:** (enum) The unit the timer uses, as set in timer_create.

|Argument |Type    |Name   |Desc   |
|-------- |----    |----   |-------|
|0        | map    |timer  | The timer to check.       |

Returns the unit (using the `time` enum) the timer uses, as was set when the timer was created. 

For a list of these units, refer to the page for [`timer_create`](https://github.com/kemonologic/fuwafuwa/wiki/timer_create).