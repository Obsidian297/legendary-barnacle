#Sources 
https://www.monolithicpower.com/en/learning/mpscholar/analog-to-digital-converters/detailed-analysis-of-adc-architectures/delta-sigma-adcs

https://www.ti.com/content/dam/videos/external-videos/en-us/7/3816841626001/6228191712001.mp4/subassets/adcs-sar-delta-sigma-basic-operation-presentation.pdf

This is a special type of [[ADC]]

# Why to Oversample?

$$OSR =\frac{fs}{2fB}$$

The [[Mixed IC Design#SQNR|SQNR]] is $6.02N+1.76+10\log\left( \frac{fs}{2fB} \right)$

ENOB = N + r/2, where the OSR is $2^r$

# Noise Shaping

We want the [[Noise]] [[Power]] to be less in the $-fB \rightarrow fB$

First, we will differentiate, and since noise has high frequency components and as [[Laplace Transform]], differentiation is proportional to 1/s , the noise gets pushed to the edges.

Next, we integrate to restore the initial signal.

Now, the [[Digital Filter]] will implement [[Matching Different Frequencies|decimation]], bringing it down to [[Nyquist Theorem|Nyquist Frequency]]

## More in depth view

The [[Control System#Transfer Function|Transfer Function]] of the [[OpAmp with Capacitors#Integrator|Integrator]] in the [[Z Transform]] is $\frac{z^{-1}}{1-z^{-1}}$

To make the ADC into a [[Linear System]], treat the quantizer (a 1 bit [[Comparator]]) into an adder, which adds the quantisation noise term.

The final transfer function is $$Y(z) = z^{-1}X(z) +(1-z^{-1})E(z)$$

See how there are two different terms for the input signal and the error term.

Looking at the error, we see that the nose power spectral density after shaping is $$\frac{\sigma_{n}^2}{fs}|1-e^{-j{2}\pi f/fs}|$$ 

The quantisation noise power inside the band is $\frac{2\sigma_{n}^2}{fs}\left( 2fB-\frac{fs}{\pi} \right) \sin\left( \frac{2\pi fB}{fs} \right)$

Using [[Taylor Series]], we get $$\frac{\sigma_{n}^2}{3}\frac{\pi^2}{OSR^3}$$

After noise shaping, we get 1.5 bits per doubling of the sampling frequency

ENOB = N + 1.5r - 0.86

Remember that any noise from the input will be treated as an offset and will be cancelled
## Greed

![[Pasted image 20251115112709.png]]

We can increase the [[Differential Equations#Order|Order]] of the circuit to achieve better results

This increases the demand from the digital filter

Now, we add another stage to the Sigma Delta, where the overall transfer function is 

$$Y(z) = z^{-2}X(z) + (1-z^{-1})^{2}E(z)$$


Doing the same steps as before, we get

- SQNR $\propto \frac{1}{OSR^5}$
- We are adding 2.5 bits per doubling

However, there are issues:

- Since we are integrating twice, we are very likely to saturate
	- Now, look back at the [[Algorithmic AD Converters]], we see that we are dealing with the residue, which gets pulled down to 0 in successive steps
	- The thing is, that while [[Feedback]] tries to pull it down to 0, if we integrate, we can quickly hit saturation
- 1st Order sigma delta ADCs can introduce tones, which makes non-random [[Noise]]. This will not be averaged out to 0, only random noise gets averaged out to 0



## Increasing Order

The issue with increasing the order is that [[Stability]] isn't guaranteed as seen from [[Feedback in Analog Design]]

We can quickly have an unstable system

One thing that we can do is increase the number of bits of the ADC, like say use a [[Flash Converter]], decreasing $q$. However, the [[DAC]] would also have more bits, leading to nonlinearity in the form of 

- The DAC's steps could be inequal
- Larger DAC adds delay in the feedback path, which means that we are no longer subtracting the initial value, the error being subtracted is that of the previous sampled index

#caveat 
We can use larger DACs if we use multiple current sources randomly, minimising the error

## Cascading Sigma Delta

Here, we feed the error to another Sigma Delta, and then take the difference to compensate, removing the error, although a different error (the error of the second sigma delta, which is much less), is subtracted

![[Pasted image 20251115113047.png]]

The output comes out to $$Y(z) = z^{-2} X(z) - (1-z^{-1})^{2}\space e_{2}(z)$$


However, the issue is that the cancellation isn't perfect since analog transfer functions have their own weirdness, like the leaky integrator

This could go on forever, however, there are some issues:

- Increased SNR requires an increase in the sampling rate, which is limited by [[OpAmp]]'s settling rate
- [[Noise in Analog Design]]
- It is hard to realise a perfect CMOS OpAmp



# Comparison with [[Algorithmic AD Converters]]

In both cases, we notice

- Subtraction of the [[DAC]] value, which is controlled by the output of a [[Comparator]]
	- We scale the voltages by 2 in the pipelined implementation


However, there are differences

- In Sigma Delta, we don't care about the offset voltage


When implementing the sigma delta, we see that it is very similar to the pipelined converter

# Advantages

- These converters place modest demands on component [[Matching]] and circuit requirements while giving very high quality outputs
- Due to using a coarse converter, these converters have less sensitivity



# Understanding Sigma Delta

- Oversampling
	- The nose power remains the same
	- Quantisation noise is evenly spread across all the frequencies, so a higher frequency means that the contribution of each individual frequency is less (less spectral noise density)
- Noise Shaping
	- Here, we enter an estimation of the previous sample
	- If we directly add smth to handle the noise, we won't be able to separate it out at quantisation
	- By passing the input through diff, int, we are able to add a delay between when the noise is added and when the signal is entered
	- By adding the negative noise in feedback at the start, and then doing the quantisation again
	- Thus, we are able to have 2 different transfer functions

# [[Filter]] Implementation

Half band filters are [[FIR Filter]] whose pass and stop bands are entirely symmetric

They are used for decimation in [[Sigma Delta ADC]] and up-sampling in [[Sigma Delta DAC]]

- The pass band is from $0\rightarrow \frac{fs}{4}$
- The stop band is from $\frac{fs}{4}\rightarrow \frac{fs}{2}$

The advantage of a half band design is that

- all odd coefficients except the middle one are zero
- coefficients are symmetric
