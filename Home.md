fuwafuwa is a timer system for GMS2 designed to be 1. as simple to use as possible and 2. banish "alarms" to the depths of hell

## [Setup instructions](https://github.com/kemonologic/fuwafuwa/wiki/setup)
## [Tutorial - basic use](https://github.com/kemonologic/fuwafuwa/wiki/Tutorial:-basic-use)
## [Function list](https://github.com/kemonologic/fuwafuwa/wiki/Function-list)

***

## Features:
* **Simple syntax:** Once you've made a timer, just feed it into ```timer_check``` to see if it's gone off. You can create timers in frames, milliseconds, seconds, or the latter two but frame-locked.
* **Lots of ways to modify a timer:** You might say, _this timer system is really stupid because i can just do ```alarm[5] = 8```_. But with fuwafuwa, you can not only make more than 12 timers at a time, you can check a timer's elapsed time, how long it has remaining, pause and unpause it, make it repeat, track how many times it's repeated, push it back or forward in time, execute a script when the timer finishes, and more. Wow..... you are convinced now
* **Easings and easing downsampling:** Set your desired ease type with ```timer_set_ease_type```, then check the timer's normalized progress along the easing function with ```timer_get_ease```! You can also use ```timer_get_raw``` to get a value without the ease function appled if you need it. If you don't like the smooth look, change how often the function is sampled by setting the timer's ease interval with ```timer_set_ease_interval```.

## Future features:
* Automatic timer cleanup
* Timer groups

## License

fuwafuwa includes [these easing functions under BSD license](http://www.davetech.co.uk/gamemakereasingandtweeningfunctions).
