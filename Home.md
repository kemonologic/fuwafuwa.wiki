fuwafuwa is a timer system for GMS2 designed to be 1. as simple to use as possible and 2. banish "alarms" to the depths of hell

## [Setup instructions](https://github.com/kemonologic/fuwafuwa/wiki/setup)
## [Tutorial - basic use](https://github.com/kemonologic/fuwafuwa/wiki/Tutorial:-basic-use)
## [Function list](https://github.com/kemonologic/fuwafuwa/wiki/Function-list)

***

## Features:
* **Simple syntax:** Once you've made a timer, just feed it into ```timer_check``` to see if it's gone off. You can create timers in frames, milliseconds, seconds, or the latter two but frame-locked.
* **Pausing and unpausing timers:** Timers can be paused or unpaused at any time. You can also create paused timers and unpause them later when you need them.
* **Repeating and sequential timers:** Timers can be set to repeat, either with a single time (e.g. repeat every 5 seconds) or a sequence of time values (e.g. set a timer for 5 seconds, then set a timer for 10 seconds). This functionality seamlessly integrates with `timer_check`. Additionally, `timer_check_sequence` can be used to see if  the current timer sequence has completed, and additional timers in the sequence (called nodes) can be added at any time with `timer_append`.
* **Ping-pong support:** Timers can invert their values every time they repeat or restart, useful for symmetrical animations, etc.
* **Easings and easing downsampling:** Set your desired ease type with ```timer_set_ease_type```, then check the timer's normalized progress along the easing function with ```timer_get_ease```! You can also use ```timer_get_raw``` to get a value without the ease function appled if you need it. If you don't like the smooth look, change how often the function is sampled by setting the timer's ease interval with ```timer_set_ease_interval```.
* **Script support:** Timers can run a script on completion in any instance scope.

## License

fuwafuwa includes [these easing functions under BSD license](http://www.davetech.co.uk/gamemakereasingandtweeningfunctions).
