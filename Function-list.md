## Initialization & Options

* [```_fuwa_config()```](https://github.com/kemonologic/fuwafuwa/wiki/_fuwa_config)
* [```fuwa_init()```](https://github.com/kemonologic/fuwafuwa/wiki/fuwa_init)
* [```fuwa_cleanup()```](https://github.com/kemonologic/fuwafuwa/wiki/fuwa_cleanup)
* [```fuwa_run()```](https://github.com/kemonologic/fuwafuwa/wiki/fuwa_run)

## Basic use

* [```timer_create(time, [unit], [autoDestroy])```](https://github.com/kemonologic/fuwafuwa/wiki/timer_create)
* [```timer_create_paused(time, [unit], [autoDestroy])```](https://github.com/kemonologic/fuwafuwa/wiki/timer_create_paused)
* [```timer_destroy(timer)```](https://github.com/kemonologic/fuwafuwa/wiki/timer_destroy)
* [```timer_check(timer, [nodePos])```](https://github.com/kemonologic/fuwafuwa/wiki/timer_check)

## Control

* [```timer_restart(timer)```](https://github.com/kemonologic/fuwafuwa/wiki/timer_restart)
* [```timer_pause(timer)```](https://github.com/kemonologic/fuwafuwa/wiki/timer_pause)
* [```timer_unpause(timer)```](https://github.com/kemonologic/fuwafuwa/wiki/timer_unpause)
* [```timer_get_paused(timer)```](https://github.com/kemonologic/fuwafuwa/wiki/timer_get_paused)
* [```timer_append(timer, time1, [time2, ...])```](https://github.com/kemonologic/fuwafuwa/wiki/timer_append)

## Progress information

* [```timer_get_raw(timer)```](https://github.com/kemonologic/fuwafuwa/wiki/timer_get_raw)
* [```timer_get_ease(timer)```](https://github.com/kemonologic/fuwafuwa/wiki/timer_get_ease)
* [```timer_get_elapsed(timer)```](https://github.com/kemonologic/fuwafuwa/wiki/timer_get_elapsed)
* [```timer_get_remaining(timer)```](https://github.com/kemonologic/fuwafuwa/wiki/timer_get_remaining)
* [```timer_get_duration(timer)```](https://github.com/kemonologic/fuwafuwa/wiki/timer_get_duration)
* [```timer_get_numfinished(timer)```](https://github.com/kemonologic/fuwafuwa/wiki/timer_get_numfinished)

## Basic properties

* [```timer_get_start(timer)```](https://github.com/kemonologic/fuwafuwa/wiki/timer_get_start)
* [```timer_get_end(timer)```](https://github.com/kemonologic/fuwafuwa/wiki/timer_get_end)
* [```timer_get_unit(timer)```](https://github.com/kemonologic/fuwafuwa/wiki/timer_get_unit)
* [```timer_get_unit_string(timer, [includeFramelock])```](https://github.com/kemonologic/fuwafuwa/wiki/timer_get_unit_string)
* [```timer_get_framelocked(timer)```](https://github.com/kemonologic/fuwafuwa/wiki/timer_get_framelocked)

## Repeat

* [```timer_get_repeat(timer)```](https://github.com/kemonologic/fuwafuwa/wiki/timer_get_repeat)
* [```timer_set_repeat(timer, repeat)```](https://github.com/kemonologic/fuwafuwa/wiki/timer_set_repeat)
* [```timer_get_pingpong(timer)```](https://github.com/kemonologic/fuwafuwa/wiki/timer_get_pingpong)
* [```timer_set_pingpong(timer, pingpongType)```](https://github.com/kemonologic/fuwafuwa/wiki/timer_set_pingpong)

## Timer sequences

* [```timer_check_sequence(timer)```](https://github.com/kemonologic/fuwafuwa/wiki/timer_check_sequence)
* [```timer_get_sequence_size(timer)```](https://github.com/kemonologic/fuwafuwa/wiki/timer_get_sequence_size)
* [```timer_get_sequence_curpos(timer)```](https://github.com/kemonologic/fuwafuwa/wiki/timer_get_sequence_curpos)
* [```timer_get_sequence_duration(timer)```](https://github.com/kemonologic/fuwafuwa/wiki/timer_get_sequence_duration)
* [```timer_get_sequence_duration_atpos(timer, nodePos)```](https://github.com/kemonologic/fuwafuwa/wiki/timer_get_sequence_duration_atpos)

## Time-shift

* [```timer_set_offset(timer, offset)```](https://github.com/kemonologic/fuwafuwa/wiki/timer_set_offset)
* [```timer_set_shift(timer, shift)```](https://github.com/kemonologic/fuwafuwa/wiki/timer_set_shift)
* [```timer_set_duration(timer, duration)```](https://github.com/kemonologic/fuwafuwa/wiki/timer_set_duration)

## Easing

* [```timer_get_ease_type(timer)```](https://github.com/kemonologic/fuwafuwa/wiki/timer_get_ease_type)
* [```timer_set_ease_type(timer, easeType)```](https://github.com/kemonologic/fuwafuwa/wiki/timer_set_ease_type)
* [```timer_get_ease_type_string(timer)```](https://github.com/kemonologic/fuwafuwa/wiki/timer_get_ease_type_string)
* [```timer_get_ease_interval(timer)```](https://github.com/kemonologic/fuwafuwa/wiki/timer_get_ease_interval)
* [```timer_set_ease_interval(timer, interval)```](https://github.com/kemonologic/fuwafuwa/wiki/timer_set_ease_interval)

## Active/auto-destroy

* [```timer_get_active(timer)```](https://github.com/kemonologic/fuwafuwa/wiki/timer_get_active)
* [```timer_get_autodestroy(timer)```](https://github.com/kemonologic/fuwafuwa/wiki/timer_get_autodestroy)
* [```timer_set_autodestroy(timer, autoDestroy)```](https://github.com/kemonologic/fuwafuwa/wiki/timer_set_autodestroy)

## Scripts

* [```timer_get_script(timer,[eventType])```](https://github.com/kemonologic/fuwafuwa/wiki/timer_get_script)
* [```timer_set_script(timer, executeScript, argumentArray, [eventType], [scopeInstance])```](https://github.com/kemonologic/fuwafuwa/wiki/timer_set_script)


***

## System

* ```fuwa_get_clocktime()```
* ```fuwa_get_clockframes()```