fuwafuwa is a timer system for GMS2.2.5 designed to be 1. as simple as possible and 2. banish "alarms" to the depths of hell

## Features:
* Simple syntax: Once you've made a timer, just feed it into ```timer_check``` to see if it's gone off. You can create timers in frames, milliseconds, seconds, or the latter two but frame-locked.
* Lots of ways to modify a timer: You might say, "this timer system is really stupid because i can just do ```alarm[5] = 8```". But with fuwafuwa, you can not only make more than 12 timers at a time, you can check a timer's elapsed time, how long it has remaining, make it repeat, track how many times it's repeated, push it back or forward in time, execute a script when the timer finishes, and more. Wow..... you are convinced now
* Easings and ease downsampling: Set your desired ease type with ```timer_set_ease_type```, then check the timer's normalized progress along the easing function with ```timer_get_ease```! You can also use ```timer_get_raw``` to get a value without the ease function appled if you need it. If you don't like the smooth look, change how often easings are sampled by setting their ease interval with ```timer_set_ease_interval```.

## Future features:
Automatic timer cleanup
Timer groups

***

## Setup instructions:

1. Choose a controller (this can be a new one or one of your own, but it must always exist/be persistent!)
2. Add ```fuwa_create()``` to your controller's Create Event
3. Add ```fuwa_cleanup()``` to your controller's Destroy or Clean Up event
4. Add ```fuwa_run()``` to your controller's Begin Step event.
5. _(optional)_ In ```_fuwa_config()```, the following settings are available:
    * _FUWA_OPTIONS_FRAMERATE will automatically determine your framerate with game_get_speed. If you'd like to override this, set it here.
    * _FUWA_OPTIONS_TIMER_CLEAN_INTERVAL controls how often (in frames) deactivated timers are scanned and cleaned up
6. Start setting some timers

[Function list](https://github.com/kemonologic/fuwafuwa/wiki/Function-list)