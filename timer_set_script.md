`timer_set_script(timer, executeScript, argumentArray, [scopeInstance])`

**Returns:**  (none)

|Argument |Type    |Name   |Desc   |
|-------- |----    |----   |-------|
|0        | map    |timer  | The timer to modify.       |
|1        | script    |executeScript|The script to assign to the timer.       |
|2        | array |argumentArray|The arguments to send into the script (use `[]` for no arguments)|
|3        | inst* |scopeInstance|What instance to run the script with (default: instance that created the timer)|

Sets a script to be automatically run once at timer completion with the specified arguments. This functionality also works with repeating timers - in that case, the script will be run on the same step the timer is restarted.

By default, the script will be run under the scope of the instance that created the timer, but if you'd prefer another instance to run it (for example, if the timer instance is being destroyed), you can pass an instance ID into `scopeInstance` to run the script under that instance's scope instead.

Note that the script will not run if the instance set to run it does not exist when the timer is completed.