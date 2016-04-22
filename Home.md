Welcome to the Angry-Neighbors-Safety-Liveliness- wiki!

## Objectives ##
• Learn to promote safety and liveliness

• edu.westga.neighbors.application

– Contain the main method which prints “Begin” to the screen,
begins all threads, waits for 10 seconds, then sends a stop signal
to each of the threads, then prints “End” to the screen. (The
end message lets me know the program terminated successfully.)
There’s only two threads in this program which represent the
two neighbors.

• edu.westga.neighbors.model

– public Field(): Sets an internal int named visitors to 0. This
is just a counter class and should not be a semaphore and will
not call wait or notify and no methods are synchronized. This
represents the strawberry field in the problem story.

∗ public void enter(): Increments visitors by 1. If visitors ever
hits 2, throw an IllegalStateException that the neighbors are
fighting!

∗ public void leave(): Decrements visitors by 1.

– public Neighbor(String name, Field field) implements Runnable:
Sets up a Neighbor with a name, a field for strawberries, a neighbor
to null, as wells as a keepWorking boolean which is set to
true.

∗ public void run(): First, checks to see if neighbor is null. If
so, throw an IllegalStateException. Does the following on an
loop as long as keepWorking is true. A message should be
displayed before entering and before exiting the field.

1. (a) raise the flag
1. (b) if the neighbor’s flag is raised, lower the flag and go back to step a.
1. (c) Enter the field
1. (d) pick berries for 0.5 seconds
1. (e) Leave the field
1. (f) lower the flag
1. (g) Wait 2 seconds

∗ public void stop(): set keepWorking to false.

∗ public void setNeighbor(Neighbor neighbor): set the neighbor.
Must be done before the thread is started.

– public Peterson: Please read the description for problem 7.8 in
the book for the description of the Peterson indicator. Modify
your program accordingly to accommodate Peterson’s indicator.
In keeping with the problem description, neighbors are numbered
1 and 2, therefore you should modify your Neighbor class to
accommodate a numeric label and Mr. Peterson’s indicator. The
Peterson indicator starts at 1. It must have these two methods:

∗ public void set(int value): sets the indicator to the opposite
neighbor

∗ public int getStatus(): gets the current status of the indicator