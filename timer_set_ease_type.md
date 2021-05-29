`timer_set_ease_type(timer)`

**Returns:** (none)

|Argument |Type    |Name   |Desc   |
|-------- |----    |----   |-------|
|0        | map    |timer  | The timer to check.       |
|1        | enum   |easeType  | Desired easetype for the timer.       |

Sets the ease function used for the timer when [timer_get_ease](https://github.com/kemonologic/fuwafuwa/wiki/timer_get_ease) is called. 

The following functions are available - please refer to [easings.net](https://easings.net) for a visual of how each one works.

|enum     |Notes
|-------- |----|
|easetype.none|Ease value will not be updated.
|easetype.linear|Identical to the value returned by [timer_get_raw](https://github.com/kemonologic/fuwafuwa/wiki/timer_get_raw) (no ease function is applied)
|easetype.percent|Returns 0-100 (raw * 100) - not a real easing function!
|easetype.easeInQuad|
|easetype.easeOutQuad|
|easetype.easeInOutQuad|
|easetype.easeInCubic|
|easetype.easeOutCubic|
|easetype.easeInOutCubic|
|easetype.easeInQuart|
|easetype.easeOutQuart|
|easetype.easeInOutQuart|
|easetype.easeInQuint|
|easetype.easeOutQuint|
|easetype.easeInOutQuint|
|easetype.easeInSine|
|easetype.easeOutSine|
|easetype.easeInOutSine|
|easetype.easeInCirc|
|easetype.easeOutCirc|
|easetype.easeInOutCirc|
|easetype.easeInExpo|
|easetype.easeOutExpo|
|easetype.easeInOutExpo|
|easetype.easeInElastic|
|easetype.easeOutElastic|
|easetype.easeInOutElastic|
|easetype.easeInBack|
|easetype.easeOutBack|
|easetype.easeInOutBack|
|easetype.easeInBounce|
|easetype.easeOutBounce|
|easetype.easeInOutBounce|