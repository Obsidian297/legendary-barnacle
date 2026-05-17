Here, we are designing [[Basics of OpAmp Design]]

1. First, we are fixing the length
	1. This is so that the CLM effect is fixed
2. Now, using the power requirement, we find the total current, ignoring the biasing
	1. We are assuming each branch has the same current, since we don't know the exact distribution, this is a fine guess to make
	2. Power just gives us the max, we need another bound as well
		1. We can use [[Bode Plot#Phase Margin|Phase Margin]] + slew rate to find out the coupling [[Capacitance]] as well as the lower bound
			1. This also gives us the location of the zero
3. Now, we will find out the gain
	1. When using the [[Small Signal Modelling for MOSFET]] equations, we take the low frequency gain
		1. This means that we can ignore [[Modelling MOS' Capacitances]]
		2. This means that loading effects can be ignored, so we can directly multiply the gains of each stage
			1. This is further justified as the output of the first stage is going to the gate of the second stage
	2. Now, write the combined expression 


