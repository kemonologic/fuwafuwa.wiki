```timer_append(timer, time1, time2, [...])```

**Returns:** (none)

|Argument |Type    |Name   |Desc   |
|-------- |----    |----   |-------|
|0        | map    |timer  | The timer to modify.       |
|1        | real   |time1  | Duration of the node to add to the timer sequence.      |
|2        | real*  |time2  | Duration of an additional node to add to the timer sequence. You can continue to add arguments for more nodes as needed.|

This function appends additional nodes in the timer sequence to the end of the timer. Using this function, you don't have to define your entire timer sequence in `timer_create`, but can continue to add nodes on the fly as necessary.