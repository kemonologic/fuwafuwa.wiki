fuwafuwa is a timer system for GMS2 designed to be 1. as simple to use as possible and 2. banish "alarms" to the depths of hell. We use it internally for our projects but have made it available as a separate open-source library.

fuwafuwa was made for GMS 2.2.5, but works in 2.3.0+ as well. If you run into problems in 2.3.0, please re-import the library and try again, as the importer seems to break and wipe functions occasionally.

For support, feel free to join the [Deerbell Discord](https://t.co/3uZHmwuzn3).

## [Setup instructions](https://github.com/kemonologic/fuwafuwa/wiki/setup)
## [Function list](https://github.com/kemonologic/fuwafuwa/wiki/Function-list)
## [Guide to migrating projects from 1.1.x to 1.2.0](https://github.com/kemonologic/fuwafuwa/wiki/Migration-guide:-1.1.x-to-1.2.0)

***

## Tutorials

[Tutorial: Basic use](https://github.com/kemonologic/fuwafuwa/wiki/Tutorial:-basic-use)

[Tutorial: Repeat & timer sequences](https://github.com/kemonologic/fuwafuwa/wiki/Tutorial:-repeat-&-timer-sequences)

[Tutorial: Progress values (raw, eased, pingpong)](https://github.com/kemonologic/fuwafuwa/wiki/Tutorial:-progress-values-(raw,-eased,-pingpong))

***

## Features
* **Simple syntax:** Once you've [created a timer](https://github.com/kemonologic/fuwafuwa/wiki/timer_create), just pass it to [```timer_check```](https://github.com/kemonologic/fuwafuwa/wiki/timer_check) in your Step event to see if it's gone off. You can create timers in frames, milliseconds, seconds, or the latter two but frame-locked.
* **Pausing and resuming timers:** Timers can be [paused](https://github.com/kemonologic/fuwafuwa/wiki/timer_pause), [resumed](https://github.com/kemonologic/fuwafuwa/wiki/timer_resume), or [restarted](https://github.com/kemonologic/fuwafuwa/wiki/timer_restart) at any time. You can also [create stopped timers](https://github.com/kemonologic/fuwafuwa/wiki/timer_create_stopped) in advance and resume them later when you need them.
* **Repeating and sequential timers:** Timers can be [set to repeat](https://github.com/kemonologic/fuwafuwa/wiki/timer_set_repeat), either with a single time (e.g. repeat every 5 seconds) or a sequence of time values (e.g. set a timer for 5 seconds, followed by one for 10 seconds). This functionality seamlessly integrates with `timer_check`. You can [check whether the current sequence has completed](https://github.com/kemonologic/fuwafuwa/wiki/timer_check_sequence), and [append additional nodes](https://github.com/kemonologic/fuwafuwa/wiki/timer_append) to the timer sequence.
* **Ping-pong support:** Timers can be set to [invert their values](https://github.com/kemonologic/fuwafuwa/wiki/timer_set_pingpong) every time they repeat or restart, useful for symmetrical animations, etc.
* **Normalized progress, easings, and easing downsampling:** You can [check the normalized progress](https://github.com/kemonologic/fuwafuwa/wiki/timer_get_raw) of a timer (from 0-1), but if you [set an easing function](https://github.com/kemonologic/fuwafuwa/wiki/timer_set_ease_type), you can also track its progress [along that easing function](https://github.com/kemonologic/fuwafuwa/wiki/timer_get_ease). If you don't like a smooth look, change how often the function is sampled by [setting the timer's ease interval](https://github.com/kemonologic/fuwafuwa/wiki/timer_set_ease_interval).
* **Script support:** Timers can [run a script on completion, timer resume, or timer halt](https://github.com/kemonologic/fuwafuwa/wiki/timer_set_script) in any instance scope.

## License

fuwafuwa includes [these easing functions under BSD license](http://www.davetech.co.uk/gamemakereasingandtweeningfunctions).

