Unlike the [[Fourier Transform]] or [[Laplace Transform]], this transform takes [[Signals]] from one time domain to another time domain

This transform is highly useful for bandpass signals

Let's analyse for a [[Linear System]]

The Hilbert Transform simply [[Phase]] shifts all frequency components of the input by $-\frac{\pi}{2}$ radians

$$H(f) = -jsgn(f)$$
- $|H(f)| = 1$ for all $f$
- $\angle{H(f)} = \frac{-\pi}{2}$ for $f>0$ 
- $\angle{H(f)} = \frac{\pi}{2}$ for $f<0$ 

To obtain the Hilbert Transform of the signal, we perform the [[Convolution]] of the signal with $\frac{1}{\pi t}$

$$\hat{x}(t) = x(t) \otimes \frac{1}{\pi t} = \frac{1}{\pi} \int_{-\infty}^{\infty} \frac{x(\tau)}{t-\tau} d\tau$$
Where $\hat{x}(t)$ is the Hilbert Transform of $x(t)$

# Properties of Hilbert Transform

- $\hat{\hat{x}} = -x$
- [[Parseval's Theorem]] holds tru
- $x(t), \hat{x}(t)$ have [[Orthogonality]]
- Given that we have 2 signals are have non overlapping frequency components, $m(t), c(t)$, with the latter signal being high pass, the Hilbert transform of the product will be $$\hat{m(t)c(t)} = m(t)\hat{c}(t)$$
# Analytic Signals

Let $x(t)$ be a real valued signal

$$x_{p}(t) = x(t) + j\hat{x}(t)$$
Using the Hilbert Transform, we can find out the envelopes or the trace of the amplitudes of the function




