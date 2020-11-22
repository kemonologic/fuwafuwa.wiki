## Internal
* ```_timer_config()```
* ```timer_run()```
* ```timer_deactivate()```
* ```timer_clean_deactivated()```
* ```timer_update_ease_interval_next()```

## Basic use

* ```timer_create(time, [unit], [isAutoDestroy])```
* ```timer_destroy(timer)```
* ```timer_check(timer)```
* ```timer_reset(timer)```

## Progression

* ```timer_get_raw(timer)```
* ```timer_get_ease(timer)```
* ```timer_get_elapsed(timer)```
* ```timer_get_remaining(timer)```
* ```timer_get_numfinished(timer)```

## Basic properties

* ```timer_get_start(timer)```
* ```timer_get_end(timer)```
* ```timer_get_unit(timer)```
* ```timer_get_framelocked(timer)```

## Repeat
* ```timer_get_repeat(timer)```
* ```timer_set_repeat(timer, isRepeating)```

## Shift
* ```timer_set_offset(timer, offset)```
* ```timer_set_shift(timer, shift)```

## Easing
* ```timer_get_ease_type(timer)```
* ```timer_set_ease_type(timer, easeType)```
* ```timer_get_ease_interval(timer)```
* ```timer_set_ease_interval(timer, interval)```

## Active/auto-destroy
* ```timer_get_active(timer)```
* ```timer_get_autodestroy(timer)```
* ```timer_set_autodestroy(timer, isAutoDestroy)```

## Scripts
* ```timer_get_script(timer)```
* ```timer_set_script(timer, script)```