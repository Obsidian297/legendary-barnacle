# Clock Recovery

- Ensure that the input wave has sufficient number of edges
- Ensure that we can shift the input to the middle of the clock
- Perform data formatting
	- Make a frame, add a bunch of edges, like header


The data goes into the charge pump, which help in averaging

We will use detectors to understand how the input is changing

# Hogg Detector

![[Pasted image 20251127184530.png]]

This is a linear [[Phase]] detector.

We clock with both clock and clockbar and feed into two [[Flip Flops]]

It will either produce full pulses or half width pulses.

#elab The reason why we have two XORs is to handle the case where the input is lagging the clock. The DN output handles that case

Now, what we will do is feed X, Y into [[Phase Locked Loop|current pump]], essentially taking the difference between the two.

When we take the average of UP, DN, we get the sign and magnitude of the phase difference.

# Bang Bang Detector

Here, we just sample 3 points. 

It is called bang bang because it can detect phase difference over any range of values

![[Pasted image 20251127184548.png|650]]

# Detector Issues

- One issue is that [[Sizing]] needs to be done very carefully so that the [[Logic Gates]] don't eat up the pulses
- There will be delays due to the logic gates and flip flops, which needs to be compensated
	- Analyse using [[STA]]

## Vernier Delay

Using [[Logical Effort]], I can use a fork to generate finer delays than we can possible in hardware.

Using [[Voltage Controlled Oscillator|starved inverters]], we can generate fine delays


