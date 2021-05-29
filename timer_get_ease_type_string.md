`timer_get_ease_type_string(timer)`

**Returns:** (string) The easetype the timer uses as a string.

|Argument |Type    |Name   |Desc   |
|-------- |----    |----   |-------|
|0        | map    |timer  | The timer to check.       |

Returns the easetype set for the timer **as a string**, This is useful for debugging various ease methods on a GUI, for example.

I won't be listing all the strings, since they're just the enum with `easetype.` cut off (e.g. `easetype.easeInCubic` will return `easeInCubic`. For a list of the enumtypes, see [```timer_set_ease_type```](https://github.com/kemonologic/fuwafuwa/wiki/timer_set_ease_type).