`_fuwa_config()`

**Returns:** (none)

|Argument|Type|Name|Desc   |
|--------|----|----|-------|
|None    |    |            |

Contains configuration and needed macros for fuwafuwa. **Most users will not need to change these settings!** The available options are listed below. 

|Macro  |Default|Desc   |
|-------|-------|-------|
|`_FUWA_OPTIONS_FRAMERATE`|`game_get_speed`|Speed of the game in FPS. Used to determine the correct value for framelocked timers that use ms or s units. Change if `game_get_speed` is for some reason likely to be accurate for your game.|
|`_FUWA_OPTIONS_TIMER_CLEAN_INTERVAL`|300|Interval (in frames) at which timers are checked to determine if they belong to destroyed instances and need to be removed.|
|`_FUWA_OPTIONS_DISABLE_AUTODESTROY`|false|If enabled, turns off periodic garbage collection and forces `autodestroy` to false on all timers. You must destroy timers you create if enabled to prevent memory leaks.|
|`_FUWA_OPTIONS_USE_BASE_UNITS`|false|If enabled, fuwafuwa will skip conversion and always return ms (for non-framelocked units) and frames (for framelocked units) instead of the unit the timer was set in. For example, if a timer is set for 5 seconds, getting its interval will return 5000 if this is enabled.|