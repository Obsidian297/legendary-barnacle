# Properties


![[Pasted image 20240222185856.png]]

$\int_{- \infty}^{\infty} f(x) \delta (kx-a) \space dx = \frac{1}{k}f(a)$

This is a helpful property to extract or sift for a particular value

The way to think about the  Dirac Delta is that it is a rectangle with constant area of 1. Now, shrink the width of the rectangle. This means that we will have to increase the height of the rectangle
# [[Laplace Transform|Laplace Transform]]
![[Pasted image 20240222190005.png]]

# Discrete Delta
In the discrete realm, the delta function is defined as

![[Pasted image 20240807112138.png]]

# Impulse Train

This is used to model [[Nyquist Theorem|Sampling]]

This is basically a string of impulses, spaced out.

## Pulse 

We see that regardless of when the pulse started or ended, the Fourier transform will be symmetric about the origin

# [[Nyquist Theorem|Sampling]] an analog signal

Given the input frequency as $f_{in}$ and the sampling frequency as $f_{s}$

The [[Fourier Transform]] of a sin function after going through an impulse train is $$V(f) = \frac{V_{p}f_{s}}{2j} \Sigma_{k=-\infty}^{\infty}[\delta(f-f_{in}-kf_{s}) - \delta(f+f_{in}-kf_{s})]$$

# Practical Sampling

- The [[Capacitance]] won't be able to fully charge instantly, some time is needed, which means that we aren't dealing with delta functions, we are dealing with pulses
- Also, the Fourier transform of a pulse is a sinc, which has two more problems:
	- Perfect pulse is impossible to construct due to infinite frequency content
	- Sinc has multiple zero crossing, which makes it impossible to construct an inverse function

