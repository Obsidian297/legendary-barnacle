# Using [[MOSFET]]

Here, we will use an nMOS and a holding [[Capacitance]]

This has two problems

- nMOS performs worse in the positive half cycle
- Clock feedthrough: The parasitic capacitance of the gate and drain forms a voltage divider with the holding capacitor. This causes massive voltage swing, as it is going rail to rail
- Channel Charge Induction: Once the voltage is disconnected, the charges in the inversion channel will cause transients

# [[CMOS Design#Transmission Gate|Transmission Gate]]

The above issues can be fixed using a transmission gate

- Typically, we use unequal size MOS while making a transmission gate to equalise the conductance. However, to avoid clock feedthrough, we make them the same size
- To avoid the charge injection, we add a dummy transmission gate with Gate and Source shorted and feed it a complimentary clock. Also, the transmission gate has half the width. This allows the two capacitances to be matched. This allows the charge induction to be more or less cancelled out
	- We are shorting the gate and source so that we are only dealing with one signal

# Bottom Plate Sampling

In actual implementation, the sample and hold capacitor has parasitic capacitances associated with it. These are highest for the physical bottom plate, NOT THE BOTTOM PLATE IN THE CIRCUIT DIAGRAM.

We can connect the input source to the bottom plate, so that the parasitic capacitance is brought to the same potential as the input source during sampling

![[Pasted image 20250916094043.png]]
## Functioning

- First, the [[Nyquist Theorem|sampling]] signal and the [[Feedback#Buffer|buffer]] switch is closed, but the output switch is open. The capacitor charges up. Sampling is only done when $\phi_{1}$ is ON
	- Technically, this is a follow and hold circuit
- Now, $\phi_{1}$ turns off, but $\phi_{2}$ is on. This is to avoid charge injection that will happen when $\phi_{1}$ turns off
- Now, $\phi_{2}$ turns off, but $\phi_{3}$ is also off. This time period is just large enough so that the channel charge at $\phi_{2}$ goes to $V_{in}$
	- From the channel charge's POV, it can either go to $C_{H}$ or the voltage source, which could either be
		- ideal, in which case, it can sink infinite charge
		- or, it will have low input impedance, which makes it much more attractive than the open circuited capacitor
	- This time is when the [[OpAmp]] is operating without feedback, which means that in these circuits, the OpAmp needs to have less gain, else there will be [[Noise]] pickup
- Now, bootstrapping occurs
	- Input impedance occurs with reference to the voltage, so if we drive the wire with the 

There is a trade-off here
- If we go faster, we will need wider switch size, which leads to less resistance
- However, if we go faster, the larger switch size means that there is more charge induction happening, which will lead to more inaccuracy 

## Clock Generation

![[Pasted image 20250820175702.png]]

This is a simple clock-generating circuit, it is an [[Flip Flops|SR Flop]] 

We will be using low-[[Power]], low length transistors to create the clock generator

