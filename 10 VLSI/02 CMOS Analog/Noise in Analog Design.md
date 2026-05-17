This page deals with the role [[Noise]] plays in [[Analog Design]], as well as [[Random Process]]

There are multiple sources for noise
- The cables of the [[Oscilloscope]]
- From the components
- From the supply

As a designer, we only have control over the components.

# Characterising Noise

We can measure the [[Power]] of the noise, using $\frac{V^{2}}{R}$

Let's neglect the load resistance because we don't know what the load is

We can use average power as seen in [[Signals]] $$P_{avg} = \lim_{T\rightarrow\infty}\frac{1}{T}\int_{-T/2}^{T/2}v_{n}^{2}(t)dt$$

#caveat 
There is a point: how long do we measure the noise?

We see the following terms come up:
- RMS voltage is $\bar{v}_{n}=\sqrt{P_{av}}$
- Mean square voltage $\bar{v}_{n} = P_{av}$

# Analysing Frequencies

One way we can find out which frequencies are part of the noise is by using a series of BandPass [[Filter]] with a 1Hz window. By putting this through the noise, we get a plot for $\frac{V^{2}}{f}/f$ plot

We define a [[Basics of Electrical Engineering#RMS|RMS term]], defined as $V/\sqrt{Hz}$, tho typically we use mean square

This is because when dealing with multiple noise sources, their power adds up, but not their RMS, unless the noise sources are uncorrelated

# Noise Sources
## [[Temperature]]

Temperature causes random motion, which can add upto noise

More resistance leads to more noise.

$$S_{\text{n, thermal}} (f)= 4KTR$$

(Assuming 1Hz window)

## Noise in [[MOSFET]]
#Sources https://www.viksnewsletter.com/p/a-guide-to-noise-sources-in-mos-transistors


- There is some noise caused by the channel (since that acts as a resistance)
	- This is given by $$\bar{I^{2}_{n}}=  4KT \gamma g_{m}$$
		- #caveat This leads to a very interesting point, should we minimise or maximise $g_{m}$
			- If we are using the MOS as a current source, we will want to minimise $g_{m}$
			- If we are using it as [[MOSFET Amplifier]], we will want to increase $g_{m}$
- Some noise caused by the electrons moving into empty states in the [[Atomic Spectra]], this causes Flicker Noise
	- It is inversely proportional to the frequency of operation $$S_{\text{1/f noise}}=\frac{K}{C_{ox}WL}\frac{1}{f}$$
	- PMOS gives less flicker noise

I will use the [[Basics of Solving Circuits#Thevinin's Theorem|Thevinin to Norton]]. I will multiply by $g_{m}^{2}$ 

# Procedure for Analysis

1. Identify sources of noise
2. Find the [[Control System#Transfer Function|Transfer Function]]
3. Determine the output spectrum due to each source
4. Add all of the contributions at the output
	1. If they are uncorrelated, we can simply add them up
# Input Referred Noise

It is not fair to compare the quality of the circuit based on the output. A major reason is say we have a noiseless gain. Then, our noise from previous stages would be amplified.

Looking just from the output side, we would have no idea where the noise is coming from.

Hence, we will divide the output noise PSD with the square of the gain to get the input referred noise.

$$SNR = \frac{V^{2}_{out}}{V^{2}_{n,out}}$$

# Environmental Noise

Using a [[Differential Amplifier]], our device noise isn't being cancelled, in fact, it will be added


# SNR's relevance

Let's take a voltage divider.

If we look at just the noise delivered to the output node, we get $\bar{V^{2}_{n}} = 4kT(R_{1}\parallel R_{2})$

This is strange, regardless of if we are dealing with the resistance in the path, we see the same dependence on the two resistances.

This is where SNR comes into play

![[Pasted image 20250922223056.png]]

# Passing through an [[RC Filter]]

When we take an RC filter and do the noise analysis, we get the following

![[Pasted image 20250922223306.png]]

The interesting thing is that the total [[Power]] delivered by the noise is independent of the resistance

