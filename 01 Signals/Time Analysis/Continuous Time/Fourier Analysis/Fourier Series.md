The Fourier posits that any periodic function can be shown to be a sum of sines and cosines. In other words, the function is a [[Linear Combo]] 

$$x(t) = a_{0}+ \Sigma_{n=1}^{\infty} a_{n}cos(n \omega _{o}t) +  b_{n}sin(n \omega _{o}t)$$

$x(t)$ shares the same fundamental frequency as the sin and cos that it is composed off of.

The coefficients are given by

$a_{0}= \frac{1}{T_{o}} \int_{T_{o}}x(t)dt$ 

$a_o$ is just the average value of the function

To find $a_{n},b_n$, multiply to the whole expression by $cos(n \omega_{o}t)$ and integrate.

$a_{n}= \frac {2}{T_{o}} \int_{T_{o}}x(t)cos(n \omega_{o}t)$ 

$b_{n}= \frac {2}{T_{o}} \int_{T_{o}}x(t)sin(n \omega_{o}t)$ 

# Square Wave

Square wave can be written as 

$square(t) = \Sigma_{n = 0}^{\infty}\frac {1}{2n+1} sin((2n+1)\omega t)$ 

# Fourier for Non-Periodic Functions

Say you have an $f(x)$ defined on an interval $[-L, L]$ , Fourier's can still be applied on it, as follows

$f(x) = a_{o}+ \Sigma_{n=1} ^{\infty} a_{n}cos\left(\frac{n \pi x}{L}\right) + b_{n}sin\left(\frac{n \pi x}{L}\right)$ 

Where

$a_{n}= \frac {1}{L} \int_{-L}^{L} f(x) cos\left(\frac{n \pi x}{L}\right) dx$ 

$b_{n}= \frac {1}{L} \int_{-L}^{L} f(x)sin\left(\frac{n \pi x}{L}\right) dx$ 
# Expo Fourier

To make it into a more compact notation, we can use [[Complex Number#Euler's Identity|Euler's Identity]]

$e^{\pm j n \omega t} = cos(n \omega t) \pm j sin(n \omega t)$ 

$x(t) = \Sigma_{n= - \infty}^{\infty} \space D_{n}\space e^{j  n \omega t}$ 

Using [[Fourier Analysis#Fourier's Trick|Fourier Trick]]

$D_{n}= \frac {1} {T_{o}}\int x(t) e^{-j n \omega t} dt$

$D_{o}= \frac {1} {T_{0}}\int x(t) dt = a_o$

## Relating with Fourier Series

$D_{n}= \frac {2} {T_{o}} [\int _{T_{o}}x(t) cos(n \omega _{o} t) - j \int _{T_{o}}x(t) sin(n \omega _{o} t) ]$

$D_{n}= \frac {1} {2} (a_{n} - j b_{n})$ 

$D_{-n}= \frac {1} {2} (a_{n} + j b_{n})$ 

Observe that $a_{n} - jb_{n}= \sqrt{({a_{n}^{2} + b_{n}^{2}})}e^{i \space tan^{-1} (\frac {-b_n}{a_{n}})} = c_{o}e^ {\angle\theta}$ 

Amplitude spectrum of magnitude vs frequency is an even function

Whereas the phase vs frequency is an odd function

#elab 
The reason why we go from $-\infty$ to $\infty$ is that 

$cos(\omega x) = \frac {e^{\omega x} + e^{- \omega x}} {2}$

IE, real values are yielded, as we are analyzing a real function.

This is much more convenient for [[Integral Calculus]] and [[Derivative]]

