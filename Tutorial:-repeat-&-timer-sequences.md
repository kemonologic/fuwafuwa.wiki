# _Difference and Repetition_

## Repeating timers

Timers can be set to repeat, meaning that they will still return `timer_check` when completed, but also automatically restart themselves.

### Create event

    myTimer = timer_create(1000); // Sets the timer to 1000 milliseconds.
    timer_set_repeat(myTimer, true); // Sets the timer to repeat every time it's finished.

### Step event

    if (timer_check(myTimer)){
        show_debug_message("beep.... beep....");
    }

This will print a message every 1000 milliseconds (1 second) that passes in real-time. 

## Timer sequences

When you create a timer with a single time value (we'll use 1000 milliseconds, from the previous example) and set it to repeat, it will always repeat every 1000 milliseconds. This is because you've created a timer with a single *node*. But what if next time the timer repeats, you want to set it to a different duration (say, 500 milliseconds?) You do it by adding another node:

### Create event

    myTimer = timer_create([1000,500]); // Sets the timer to run for 1000 milliseconds, then 500 milliseconds.
    timer_set_repeat(myTimer, true); // Sets the timer to repeat every time it's finished.

This way, you can have multiple intervals in a single timer, referred to as a *timer sequence*. When a timer is out of available nodes, it will continue to repeat the last one until more nodes are added. And just as you can `timer_check` to see if a timer has gone off, you can `timer_check_sequence` to see if the entire sequence has completed.

### Step event

    if (timer_check_sequence(myTimer)){
        show_debug_message("All finished!");
    }

This will print a message after both the first and second timers in the sequence have completed (1500 milliseconds).