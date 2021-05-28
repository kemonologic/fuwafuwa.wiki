`timer_get_unit_string(timer, includeFramelock)`

**Returns:** (string) The unit the timer uses, as set in timer_create, as a string.

|Argument |Type    |Name   |Desc   |
|-------- |----    |----   |-------|
|0        | map    |timer  | The timer to check.       |
|1        | bool*    |includeFramelock| Include "(framelocked)" text for framelocked second or millisecond units (default: true) |

Returns the unit the timer uses, as set in timer_create, **as a string**, with the option to append an indication to whether the unit is framelocked. This is useful for displaying the unit on a GUI, for example.

|Time unit        |includeFramelock|String |
|--------         |----            |-------|
|`time.frames`    | n/a            |frames | 
|`time.ms`        | n/a            |ms     | 
|`time.s`         | n/a            |s      |
|`time.msframes`  | true           |ms (framelocked)      |
|`time.msframes`  | false          |ms     |
|`time.sframes`  | true            |s (framelocked)      |
|`time.sframes`  | false           |s     |
