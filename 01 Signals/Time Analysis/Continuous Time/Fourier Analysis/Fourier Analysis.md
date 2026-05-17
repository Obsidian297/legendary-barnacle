The Fourier's converts a function in time domain to frequency domain


# Advantages of Frequency Domain

Analysis is much easier
-  We can find out the composition of a function
- Understanding what frequency processing measures need to be taken


# Fourier's Trick
Also called twiddle function

Here, we multiply both sides by a function and then integrate.

These functions are [[Orthogonality|orthogonal]]

The chosen function $g(x)$ has the following property

$\int _{cycle} f(x)g(x) dx = 0$ 

For $sin(n \omega t)$, the ideal function is either $sin(m \omega t)$, where $n \neq m$ or $cos(k \omega t)$, where $k \in \mathbb{R}$. Both integrals of [[Trig]] functions yield 0 when integrated over a full cycle.

If we multiply by $sin(n \omega t)$, we will obtain $\frac {cycle} {2}$


For $e^{j n \omega t}$, we multiply by $e^{- j m \omega t}$, getting 0 if $n \neq m$

If $n = m$, we get $cycle$ as the value


#caveat 
Frequency corresponding to 0 tells us about the DC voltage
#elab 
To think about this more, the orthogonal function helps us decipher the [[Phase]] of each component 

# [[Basics of Electrical Engineering#Bandwidth|Bandwidth]] in terms of Fourier

It is the difference in the highest and lowest spectral components.

# Fourier at Discontinuities

Fourier at discontinuities takes the average value of the RHS and LHS

# Negative Frequencies
#elab 

Negative frequency doesn't make much sense for sinusoids, but the Fourier transform doesn't break up a signal into sinusoids, it breaks it up into [[Complex Number#Euler's Identity|complex sinusoidals]]
These are actually spirals, spinning around in the complex plane:

![complex exponential showing time and real and imaginary axes](https://i.sstatic.net/eCpbp.gif)

Spirals can be either left-handed or right-handed (rotating clockwise or counterclockwise), which is where the concept of negative frequency comes from. You can also think of it as the phase angle going forward or backward in time.

In the case of real [[Signals]], there are always _two_ equal-amplitude complex exponentials, rotating in opposite directions, so that their real parts combine and imaginary parts cancel out, leaving only a real sinusoid as the result. This is why the spectrum of a sine wave always has 2 spikes, one positive frequency and one negative. Depending on the phase of the two spirals, they could cancel out, leaving a purely real sine wave, or a real cosine wave, or a purely imaginary sine wave, etc.

The negative and positive frequency components _are_ both necessary to produce the real signal, but if you already know that it's a real signal, the other side of the spectrum doesn't provide any extra information, so it's often hand-waved and ignored. For the general case of complex signals, you need to know both sides of the frequency spectrum.

# Gibbs Phenomenon 

This refers to the approx 9% overshoot seen in Fourier Analysis

This only occurs when there is a jump discontinuity  

Adding more sin waves doesn't decrease the amplitude, it only decreases the width

# Spectrum's Periodicity

![[Pasted image 20250831203956.png]]

![[Pasted image 20250831204027.png]]

We see that after sampling with an [[Dirac Delta Function#Impulse Train|Impulse Train]], the spectrum becomes periodic.

There are repeated components around $kf_{s}\pm f_{in}$


