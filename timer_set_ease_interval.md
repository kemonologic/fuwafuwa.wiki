`timer_set_ease_interval(timer)`

**Returns:** (none)

|Argument |Type    |Name   |Desc   |
|-------- |----    |----   |-------|
|0        | map    |timer  | The timer to modify.       |
|1        | real   |interval  | Desired number of ease intervals for the timer.       |

Sets how many ease intervals the timer should use. 

By setting this value higher or lower, you change how many times the ease function is updated over the length of the time, and so can control the effective smoothness of whatever uses it (higher is smoother). 

Setting it to 2, for example, only updates the ease function twice over the length of the timer - at the start, and at the midpoint. Setting it to 0 disables this functionality and updates the ease function every frame. 

This function is generally used when smooth motion, fades, etc look a little too smooth for what you're trying to accomplish. It was added specifically when this was necessary to achieve the [stunning dialogue-fading effects seen in this cutscene](https://www.youtube.com/watch?v=axLR7edWREw]), winning several awards at the Eastern Los Angeles International Gaming Festival. 

Note: how this function works may change in future updates to be more agnostic of timer length.