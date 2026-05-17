These are circuits that are used to rectify the following issues:

- Sending [[Signals]] to communicate, we can't be sure that the circuits will be matched in terms of delay, ie, [[Phase]]
- There can be multiple data rates coming simultaneously

This is very useful when implementing various [[Communication Protocol]], such as I2C

Basically, we need to be able to match the clock edges and the data's edges 

Sadly, we need these circuits, since if we use a [[Filter]] to figure out the clock, we find out that the frequency spectrum becomes 0 at every multiple of the clock

Our first task is find out the phase difference between the clockedge and the data edge. 

This tells us that we need a **phase detector**

#caveat 
This is actually a misnomer, it measures the phase difference

The simplest implementation of a phase detector is an [[Logic Gates#XOR|XOR gate]]

Given 2 square waves, the XOR produces a HIGH, we can take the average over a given time period by using an [[OpAmp with Capacitors#Integrator|Integrator]]

The final output is $V_{o}\Delta \phi$

If I plot this over variation in $\phi$, I get a linear increase from 0 to $\pi$ and then a linear decrease from $\pi$ to 2$\pi$ 

However, the issue here is that the to inputs have to be symmetric

So an alternative is to use a [[Flip Flops]] which gets set by one of the signals, and gets reset by the other signal, both at the posedge.

This gives me a phase detector that works at $\frac{V_{0}}{2\pi}\Delta \phi$


Examples are

- [[Phase Locked Loop]]

# Basic Data Transfer Methods

## Data [[Bus]]

The simplest method of transferring data is using a data bus. 

There are two issues with data bus:
1) $n$ I/O [[Pin]]s are needed on each chip to transfer the data. With chips becoming denser, it's harder to justify having so many pins just for a data bus
2) Timing is the second concern, the receiver must meet the [[STA]] requirements. If the clock is high enough, there could be a lot of variations (either on the clock side, such as jitter, or on the chip side, such as process variations)

## Source Synchronous Interfaces

Any interface that requires a clock to help in capturing the data is called a synchronous interface.

In these circuits, we have the following advantages
