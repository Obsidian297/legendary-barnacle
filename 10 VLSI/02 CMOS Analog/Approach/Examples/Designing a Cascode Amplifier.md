In [[CMOS Analog IC Design]], we had a class when we designed a cascode [[MOSFET Amplifier]] 

This was a very interesting task, we have to balance out the [[Analog Design]], we have the following specifications:
- Gain is 45dB
- Total power consumption is $55\mu W$
- Output swing is $0.65\rightarrow 1.1$

Initially, we calculated the intrinsic gain of the circuit, using the methods [[Current Mirror#Ways to calculate the Gain|here]]

Then, we calculated the overdrive voltage using the specified gain, 0.224V.

#elab The reason why we took the overdrive voltage to be 0.2V is because, as seen in [[CMOS Assignment 1#$g_{ds}$ as a function of $L$|gds vs L]] graph here, we see that as $V_{gs}$ $g_{ds}$ tapers off due to mobility saturation, but we also can't go too low. Hence, a good value to consider is 0.2V

It is important we tackle each problem at a time, else we can easily end up screwing ourselves over.

We assumed that the biasing point should be 0.9V, as that is a voltage that lies between the swing.

#elab The reason we are picking 0.9V is because ideally, when we apply a sinusoidal signal, we want both sides to be amplified equally. Hence, we pick $\frac{V_{DD}-V_{GND}}{2} = 0.9V$

From this, we assume that M2, M1 have the same dimensions, which means that the drop across them is the same: 0.45V

# Taking a simple case

Here, we are designing an [[I2V Converter]] with power requirement. We want to find the $W/L$ ratio

1. We found the current, then we took that as the $I_{Ref}$ for an ideal current source
2. We assumed the output voltage to be 0.9V for the above reasons
3. We assumed the overdrive to be 0.2V

We simulated in [[Cadence]]

Now, instead of taking an ideal current source, we are using PMOS to generate the current.

We see that the output voltage is coming wrong. 

Now, we will start fine-tuning, we will change either
- $W/L$ 
- $V_{ov}$
	- Since $I_{D}\propto V_{ov}^{2}$, we see that playing with the bias voltage is a much more sensitive knob


Don't randomly change the knobs, think before changing

We can take $\lambda = 0.045mV^{-1}$



