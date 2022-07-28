`timer_get_script(timer)`

**Returns:** (script) Index of the script assigned to the timer, or `undefined` if no script was assigned.

|Argument |Type    |Name   |Desc   |
|-------- |----    |----   |-------|
|0        | map    |timer  | The timer to check.       |
|1        | enum* |eventType| What event slot to check (default: completion of the timer/node)|

Returns the index of the script assigned to the timer for the given event, or `undefined` if no script has been assigned.