# Progress values

By using `timer_get_raw`, you can get the progress of a timer as a value from 0 - 1 (normalized). 

### Create event

    myTimer = timer_create(1000); // Sets the timer to 1000 milliseconds.

### Draw event
    var _progress = timer_get_raw(myTimer);
    draw_set_color(c_red);
    draw_rectangle(0, 0, _progress * room_width, room_height, false); 

This will cover the screen with a red rectangle, sweeping from the left to the right side, by changing its width as a proportion of the room's width.

# Easing functions

Linear motion tends to look unnatural. By setting an easing function and using `timer_get_ease` instead of `timer_get_raw`, you can get the progress of a timer as a value along an easing function. To see how these work, check out [easings.net](easings.net), or check out the example project, which randomly chooses a new easing function every time the timer is completed.

### Create event

    myTimer = timer_create(1000); // Sets the timer to 1000 milliseconds.
    timer_set_ease_type(testTimer,easetype.easeInOutCirc);

### Draw event
    var _progress = timer_get_raw(myTimer);
    var _progressEased = timer_get_ease(myTimer);
    draw_set_color(c_red);
    draw_rectangle(0, 0, _progress * room_width, room_height / 2, false); 
    draw_set_color(c_blue);
    draw_rectangle(room_height / 2, 0, _progressEased * room_width, room_height, false); 

This will cover half the screen with a red rectangle (using the raw value of the timer), and half the screen with a blue rectangle (using the ease value of the timer) using the easing function [easeInOutCirc](https://easings.net/#easeInOutCirc).