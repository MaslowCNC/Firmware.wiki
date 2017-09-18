This is a list of relevant knowledge and discussion for the PID Processes.  It is random and haphazard, but I thought it would be beneficial to share some of the knowledge I have found in conjunction with the communities thoughts.

## Velocity PID

The following are some helpful articles:

http://digital.ni.com/public.nsf/allkb/806F6F0B775FAF32862572FA0052F2AB

### Non-Linear Response Problem

Bar did a good job characterizing the motor's velocity response profile, this profile is not constant and changes under tension:

![](https://s1.postimg.org/l056sq1un/Speed_vs_Voltage.jpg)

Using a velocity PID controller simplifies this somewhat, but is not a complete solution.  The following is a chart of two different PID settings, each spike is a 2RPM step in the desired RPM starting at 2RPM on the left and 16 RPM on the right.  The red line has a lower kI value which results in the error increasing as the velocity increases.  The Blue line has a much higher kI value, which does a good job damping down the error at higher RPMs, but causes too much damping at the low end.

![](https://discourse-cdn-sjc1.com/standard5/uploads/maslowcnc/optimized/1X/f7325195b6a533474d9dc9acb4c49f7224f6709b_1_690x463.png)

Using a PID to control a non-linear process is not great.  The literature suggested solutions seem to be **Gain Scheduling** and **Linearizing the Output**.  

### Gain Scheduling

Best I can understand, Gain Scheduling is comprised of breaking up the operating range into a series of discrete segments and applying different tuning values to each segment.  In our case, we could break up the tunings based on the input RPM, different settings for low RPM and high RPM.  I briefly tried this, and was generally unimpressed with the results, plus it clearly adds a layer of complexity.    

http://www.controleng.com/search/search-single-display/back-to-basics-how-gain-scheduling-works/52cd5aac6a456dfb6b1352494e4dd169.html

### Linearizing the Output

Alternatively, it sounds like some people attempt to linearize the output.  This sounds like it would work well for systems where the non-linearity can be easily quantified.  Although, I see a number of mentions that such linearity systems don't have to be perfect they just have to nudge things in the right direction.

https://electronics.stackexchange.com/questions/198101/how-to-tune-a-pid-controller-to-a-nonlinear-process
