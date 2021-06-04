# Progress values

## Raw (normalized) progress values

By using `timer_get_raw`, you can get the progress of a timer as a value from 0 - 1 (normalized). 

### Create event
    myTimer = timer_create(1000); // Sets the timer to 1000 milliseconds.

### Draw event
    var _progress = timer_get_raw(myTimer);
    draw_set_color(c_red);
    draw_rectangle(0, 0, _progress * room_width, room_height, false); 

This will cover the screen with a red rectangle every 1000 milliseconds (1 second), sweeping from the left to the right side, by changing its width as a proportion of the room's width.

## Eased values

Linear motion tends to look unnatural. By setting an easing function and using `timer_get_ease` instead of `timer_get_raw`, you can get the progress of a timer as a value along an easing function. To see how these work, check out [easings.net](easings.net), or compile the example project, which randomly chooses a new easing function every time the timer is completed.

### Create event
    myTimer = timer_create(1000); // Sets the timer to 1000 milliseconds.
    timer_set_ease_type(testTimer, easetype.easeInOutCirc);

### Draw event
    var _progress = timer_get_raw(myTimer);
    var _progressEased = timer_get_ease(myTimer);
    draw_set_color(c_red);
    draw_rectangle(0, 0, _progress * room_width, room_height / 2, false); 
    draw_set_color(c_blue);
    draw_rectangle(0, room_height / 2, _progressEased * room_width, room_height / 2, false); 

This will cover half the screen with a red rectangle (using the raw value of the timer) , and half the screen with a blue rectangle (using the ease value of the timer) using the easing function [`easeInOutCirc`](https://easings.net/#easeInOutCirc) every 1000 milliseconds (1 second).

## Values with pingpong applied

Timers can have a pingpong type, which when set inverts the value every time the timer completes (generally used when a timer is set to repeat). This is useful for symmetrical animations, etc, where you want something to move forward and then back. 

When a ping-pong type is set, it applies to both `timer_get_ease` and `timer_get_raw`, but both functions have an optional argument to bypass it and give you the original value.

### Create event
    myTimer = timer_create(1000); // Sets the timer to 1000 milliseconds.
    timer_set_ease_type(testTimer, easetype.easeInOutCirc);
    timer_set_repeat(myTimer, true);
    timer_set_pingpong(myTimer, pingpongtype.invertOnOdd);


### Draw event
    var _progressEased = timer_get_ease(myTimer);
    draw_set_color(c_yellow);
    draw_rectangle(0, 0, _progressEased * room_width, room_height, false); 

This will cover the screen with a yellow rectangle using the easing function `easeInOutCirc` from left to right, then uncover it from right to left, then repeat every 1000 milliseconds (1 second).