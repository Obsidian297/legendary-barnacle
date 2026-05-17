These [[ADC]] work on the phenomenon of [[Integral Calculus|integration]], implemented using an [[OpAmp with Capacitors#Integrator|integrator]]

The number that the [[Counter]] holds when the [[Comparator]] flips is proportional to the time spent for integration

Look at [[Controller#Integral Control|integral control]] to see the advantages of such a system, like smoothening out [[Noise]]

## Single Slope

The simplest form of an integrating ADC uses a single slope architecture

This takes an integrator and feeds the integrated output to a [[Feedback#Comparator|comparator]]

The problem is that the accuracy is dependent on the tolerances of the R,C values

Slight differences in the values of R,C cause changes in the conversion results

## Dual Slope

Here, we have a de-integration

#elab 
Why not differentiation? Due to the fact that when we integrate, the constant is removed for a variable amount of time

First, it'll be like the single slope ADC. Then, after a fixed time, the [[Flip Flops]] will change the integrand 

![[Pasted image 20250402160330.png]]

Then, we will count the number of clock cycles it takes for the comparator to give 0 again.

![[Pasted image 20250424143112.png]]

There is a way to further increase the noise elimination feature, we can change the fixed time of integration to be an integer multiple of 20ms, ie related to 50Hz.

#elab 
This is a big deal as seen from [[Power System]], where the mains supply is 50Hz. By choosing our integrating time as an integral multiple of 20ms, we allow enough time for the variations to cancel each other out.

# Disadvantages

- This method doesn't counter the offset voltage of the [[OpAmp]]
	- We can overcome this using a compensating capacitor
- It is quantised to one crossing of the clock, meaning that overshoot can occur

To over come the last issue, we can use a multiple slope ADC

This can be done by integrating using smaller slopes (usually 1/10th of the previous slope) so that we can cancel out the overshoot.

Recall how we used [[DAC#Concatenation|concatenation]], where the first half figures out the COARSE values and the second half figures out the FINE values

The smaller slopes will adjust the least significant [[Bits]]

#elab These smaller slopes are implemented by making the capacitance 10 times the previous valu

# Charge Balance ADC

Here, we deposit a fixed amount of charge on the capacitor. This could be made by switching on a current source for a clock period. 

The cumulative voltage is compared to the input and the number of pulses required to balance the charge.

This count is proportional to the input.

Think of this as a discrete version of the single slope ADC

