#Sources 
https://www.youtube.com/watch?v=eBHbCZo9QrM

Aliasing is when a signal gets misinterpreted as another signal.

For example

![[Pasted image 20240327124851.png]]
If red represents input signal and blue represents the [[Nyquist Theorem|sampled ]]signal, we see that at the frequency that blue has, we are misrepresenting the actual signal

# Reconstruction

Analysing in the time domain, 
Perform [[Convolution]] between the sampled function and the hold function to get a reconstructed signal


## Zero Order Hold

$h(t) = rect(\frac{t}{\tau})$

## First Order Hold

$h(t) = \Delta(\frac{t}{2\tau})$

This performs better than the rect function as the [[Fourier Transform]] of this, $sinc^{2}$ has lower values as $x \rightarrow \infty$

## Ideal Sampling

The ideal interpolation is done using a sinc function.

#elab 

The reason this is ideal (impossible) is because the ideal sinc is not possible since it lasts for infinite time

# Guard Band

Also called transition band.

To avoid overlapping periods, we add a guard band to accommodate for the non ideality of [[Filter]]

The sampling frequency here becomes $2f_{m}+GB$

# Overview

- If the input is sampled less than Nyquist rate, all components under the nyquist rate get folded into the sampling band
## Anti Aliasing [[Filter]]

Every filtering process must include an anti-aliasing filter, which is a filter with a high roll-off