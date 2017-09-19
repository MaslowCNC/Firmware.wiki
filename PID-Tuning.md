## Intro

The firmware uses two PID controllers for each axis.  The internet is full of articles describing what a PID controller is, [Wikipedia - PID Controller](https://en.wikipedia.org/wiki/PID_controller). GroundControl allows the user to tweak three values for each controller so that it is tuned properly for the user's setup.  Again, the internet is full of articles describing various philosophies about how to tune such a system, again see the Wikipedia page.

Users of a stock MaslowCNC never need to tune their PID controllers, the default settings were selected using the stock machine.  However, users with different motors or setups may benefit from some tweaking.

This purpose of this page is to document the functions built into the Firmware that allow you to test various PID settings.

## Controllers

As mentioned the firmware uses two PID controllers in series for each axis.  A positional controller and a velocity controller.  The positional controller attempts to move the router to the desired position by outputting a desired movement speed.  The velocity controller attempts to achieve the desired speed and by outputting a motor voltage.

## Velocity Controller - Tune First

Because the velocity controller is last in the stack, you want to tune it first.  The B13 command will attempt to move an axis at a requested RPM for 2 seconds while dumping the velocity error to the log.

`B13 R<1,0> L<1,0> Z<0,1> S<##> F<##> I<#>`

R,L,Z - Select Right, Left, or zAxis using a 1.  Only one axis can be enabled.
S - The starting RPM +,-
F - The finishing RPM +,-
I - The number of steps to take between the starting and finishing RPM 1 means only starting, 2 start and finish, and any higher number adds additional steps between the start and finish.  Each step will run for 2 seconds.

The log output will contain the something like the following (only much longer):

You can excerpt out the relevant data using the following sed command:

The data can then be pasted into a spreadsheet (I used google sheets) to visualize the error graph like this:

### Minimum Velocity Resolution

The encoders on the Maslow have 8148 steps per revolution and the PID compute process runs every 10 milliseconds (or 100 times per second).  This means at 1RPM each computation of the PID expects to see 1.358 steps (8148/6000).  As a result, the best velocity resolution you can achieve is between .25 RPM and .5 RPM.

This obviously makes hitting the low RPMs accurately very difficult.