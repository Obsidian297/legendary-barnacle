This is a [[Filter]] that uses discrete time frequency analysis, like [[DTFT]] and [[Z Transform]]

# [[Stability]]

If we are dealing with stored signals, then there seems to be no constraints on the zeroes and [[Singularity|Poles]]

However, if we are working with real time [[Signals]], we need the number of poles and zeroes be equal
# How to determine if a filter is high or low

#comeback 

# [[Nyquist Theorem|Sampling]] and Digital Filter

Assuming Nyquist sampling rate, we take that the frequency at $\omega = \pi$ is half of our sampling frequency.

# Group Delay

$$\text{Group Delay} = \frac{-d\phi}{d\omega}$$

This refers to how different frequencies that compose a signal will have different [[Phase]] delays after passing through a system

## Condition for linear phase

An [[FIR Filter]] will have linear phase iff the zeroes are reciprocals of one another

If poles and zeroes are reciprocal of one another, it is an all pass filter

# Diagram

![[Pasted image 20250902101419.png]]
# Windows

There are many kinds of windows that we can use 
- Hanning Window $$0.5 + 0.5cos\left(\frac{2\pi n}{N-1}\right)\text{ for -(N-1)/2 to (N-1)/2}$$
	- This looks like a Gaussian
- Hamming 
- Rectangular
- Triangular
- Blackman




# Creating A Filter

If we want to create a pure low-pass filter, ie, a rect function, we realise that we cannot because we need infinite multipliers.

Hence, we need to use a window.

Given my frequency domain rect, I will do the following
- I will take the inverse [[DTFT]]
- I will multiply that by a sinc in the time domain
- Which means I am performing [[Convolution]] in the frequency domain

This leads to use re-discovering [[Fourier Analysis#Gibbs Phenomenon|Gibbs Phenomenon]].

To fix this, we can use a [[Error Function|Gaussian Pulse]], which gives us the following points:
- $(\omega_{p}, \delta_{p})$ is the lower bound to how much you want the pass frequency to pass and with how much attenuation
- $(\omega_{s}, \delta_{s})$ is the upper bound to how much you want the stop fr

# Clock Frequency

To understand the operating clock frequency, we need to figure out what the critical path is: the path with the most delay

Typically, we taking the sampling frequency and the clock frequency to be the same

To overcome this critical path issue, we can use [[Pipelining]]

## Transposition Theorem

Here, we switch the input and output, convert adders into 