We divide the frequency range into 3 parts:

1) Low frequency (Bass)
2) Mid frequency
3) High frequency (Treble)

We will aim to to handle the extreme ends.

# Why to do MIC: Baxendall Tone Control

This uses [[Ohm's Law]] and [[Capacitance]], lower frequencies will prefer going through the resistor, while the higher frequencies will prefer going through the capacitor. 

This allows control which frequencies get boosted and which get cut.

![[Pasted image 20250807160358.png]]

The issu with this circuit is that it's analog, ie

- [[Analog Design]]
- Components can [[Instrumentation#Drift|drift]] over time
- What can be considered bass and treble changes over time

To avoid this, we can do make a [[Digital Circuit]], which allows us to use [[Digital Signal Processing]].

For this, we need to convert the analog [[Signals]] into digital

# Important Questions

When handling A2D conversion, following questions must be handled

- [[Nyquist Theorem]]: What is the sampling frequency to avoid [[Aliasing]]
	- Another concern is [[Noise]]. If say White Noise is present, then the noise will be present in the sampled signal
- [[Bits#Quantization Noise|Quantisation Noise]]
	- Some values above the quantized step will be shifted up and others will shifted down. To evaluate the noise, we need to figure out the RMS error. This comes out to be $\sigma_{n}^2=\frac{q}{12}$, where $q$ is the [[Instrumentation#Resolution|Resolution]]  
- Analog blocks: What should be the characteristics of signal conditioning

# SQNR

This is the SNR analysis due to the quantisation

$$SQNR = 6.02N + 1.76$$

As a rule of thumb, we can say that adding a bit adds 6dB of clarity

# How good is an ADC?

$$\text{Information Transfer Rate} = 2^{\text{Effective Number of Bits}}\times f_{samp}$$

$$FOM = \frac{P}{ITR}$$

# Random Points

1. As the length decreases, digital circuit improves, while analog performance decreases
2. In an IC, we always aim for [[Data Signal Handling#Differential signal|Differential]] implementation since the chip has such a [[Noise]] floor, single ended circuits don't work