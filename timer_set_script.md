`timer_set_script(timer, executeScript, argumentArray, [eventType], [scopeInstance])`

**Returns:**  (none)

|Argument |Type    |Name   |Desc   |
|-------- |----    |----   |-------|
|0        | map    |timer  | The timer to modify.       |
|1        | script    |executeScript|The script to assign to the timer.       |
|2        | array |argumentArray|The arguments to send into the script (use `[]` for no arguments)|
|3        | enum* |eventType|What event triggers the script to run? (default: completion of the timer/node)|
|4        | inst* |scopeInstance|What instance to run the script with (default: instance that created the timer)|

Sets a script to be automatically run when a timer is completed (`fuwaevent.onComplete`), resumed (`fuwaevent.onResume`), or stopped/paused (`fuwaevent.onHalt`), passing the specified arguments into that script. 

You may assign up to three scripts simultaneously (one per event). If you'd like to modify or remove scripts from their slots, you can override them by calling this function again, or return the event slot to default (running no script) by passing the relevant `eventType` and `-1` for `executeScript`.

`onComplete` works with repeating timers and sequences - in this case, the script will be run on the same step the timer repeats or the next node in the sequence begins. 

By default, the script will be run under the scope of the instance that created the timer, but if you'd prefer another instance to run it (for example, if the timer instance is being destroyed), you can pass an instance ID into `scopeInstance` to run the script under that instance's scope instead.The script will not run if the instance set to run it does not exist when the timer is completed. 

Note that scripts set to eventTypes `onResume` or `onHalt` will only fire if resuming or halting the timer actually resulted in a change of state. For example, pausing a running timer will run an `onHalt` script, but trying to pause the timer again while it's already paused will not.