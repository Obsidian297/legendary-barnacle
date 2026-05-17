This is a [[DAC]] implemented using the [[Sigma Delta ADC]] 

High [[Instrumentation#Resolution|Resolution]] DACs are widely used in high fidelity audio and many low frequency applications 

Also remember that the speaker is inherently a low pass [[Filter]], since it cannot respond to high frequency inputs.

Using a similar approach as we did for the Delta Sigma ADC, using over [[Nyquist Theorem|Sampling]] and [[Noise]] shaping, we can achieve high resolution.

Since we are dealing in the digital domain, integrating and differentiation are much easier.

We will use [[Matching Different Frequencies|Interpolate]] and then take the average, and then implement a [[Analog Filter]] for the output

Up sampling followed by a low pass filter keeps the original spectra.

# Sigma Delta Modulator for DACs

![[Pasted image 20251115113534.png]]

In the modulator, it can be purely implemented using a [[Digital Circuit]]

- Accumulator acts as the integrator
- We don't need mixed components, by picking the MSBs, we can put it in [[Feedback]]

## Accumulate and Dump

Basically, we will accumulate, and then use a [[Clock Frequency Divider]], which puts the output in a [[Flip Flops#Latch|Latch]] and then resets the accumulator.

This acts as an LPF and a decimator

![[Pasted image 20251115113615.png]]

Now, looking at the word size, let's take an example

- Each input is 8 [[Bits]] wide
- We will take 16 inputs, meaning that the max size is 12
- Taking the average, we would right shift by 4, but remember that each doubling of size leads to an ENOB increase of 0.5 bits
- This means, when we take the average, we only need to shift by 2 bits 

Now, when we look at the [[Frequency Response]], we get

#comeback 

Now estimating how much noise power is left after passing the filter:
- Approximating the maxima to be the midpoint between the two zeroes
- The attenuation comes out to be $\frac{3\pi}{2}$ for large K
- This amount of attenuation isn't adequate

To overcome this, we look at the inflection point, and then cascade many such filters

## Moving Average Filter

To improve the throughput, we can use a moving window average filter. **The [[Control System#Transfer Function|Transfer Function]] is the same**. This makes it so that we have an output every clock cycle.

This allows us to hit the 13.5dB limit. If we cascade multiple of these filters, we can increase the out-band attenuation without causing additional distortion

To manage the in-band droop, we restrict the signal to $\frac{fs}{2K}$

Now, the droop is restricted to 3.9dB

![[Pasted image 20251115134803.png]]
## [[Analog Filter#Notch Filter|Notch Filter]]

We could implement the cascade of L sinc filters using L integrators and differentiators

![[Pasted image 20251115115100.png]]

This implementation of differentiator eliminates the $K^{th}$ frequency

## Using multiple filters

- Using multiple moving average filters introduces a lot of noise
- Using multiple accum/dump filters will reduce the frequency too much

Using a mixture of these filters with different K can help shift the unnecessary peaks into the zeroes

Better to cut off the highest frequency, as they carry the most [[Noise]]

