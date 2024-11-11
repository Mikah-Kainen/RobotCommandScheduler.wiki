## Groups

Groups are containers for Scheduleables that add some behavior over the scheduleables. Some examples of this behavior are running Scheduleables in parallel or running Scheduleables in a loop. Each Group itself is a Scheduleable with the requirements of all its Scheduleables. This means groups can be composed for more complex behavior.

For example, if you wanted to move a robot 500 degrees forward while initializing an end effector position, then after both actions complete interact with an object using the end effector, you could nest groups like this:

Sequential Group \
Parallel Group \
Move Forward 500 \
Initialize End Effector \
End Group \
Interact with Object \
End Group