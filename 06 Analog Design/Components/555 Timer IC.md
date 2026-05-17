This is an IC that is very useful for clock generation. This is called an astable multivibrator

![[Pasted image 20251022085418.png]]

There are 2 [[Comparator]], which compare with 2/3 and 1/3 VCC

Whenever the [[Flip Flops]] output is low, the [[Transistor]] is turned on, causing the [[Capacitance]] to discharge

- During charging $T_{H}$, C is getting charged via $R_{A} + R_{B}$
- During Discharge $T_{L}$, C is getting discharged via $R_{B}$


By solving the equations, we get 
- $T_{H} = (R_{A}+R_{B})C \ln 2$
- $T_{L} = (R_{B}) C\ln{2}$
- $D = \frac{R_{A}+R_{B}}{R_{A}+2R_{B}}$


# Monostable Multivibrator

This is monostable, ie, stable at 0, but when it is at 1, it's unstable for some time

