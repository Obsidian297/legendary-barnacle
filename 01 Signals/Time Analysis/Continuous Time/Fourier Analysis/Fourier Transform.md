It is for aperiodic functions

**Use for one time signals**

$$X(\omega) = \int _{-\infty} ^{\infty} x(t) e^{-j \omega t} dt$$
# Dirichlet's Conditions

These are the sufficient conditions for Fourier Series to exist (ie, there are functions that violate these conditions, but do have Fourier Series)

1) Signal must have finite number of discontinuities over any finite interval
2) Signal must have finite number of maxima and minima over the given interval
3) Signal must be absolutely integrable, ie, $\int_{-\infty}^{\infty}|x(t)|dt < \infty$
   
   #elab 
   
   We take modulus for [[Complex Number]]
   
# [[Laplace Transform#Heaviside Function|Unit Step Function]]


$u(t)$ has the following property

1) It is 0 for $-\infty < x < 0$
2) It is 1 for $0 < x < \infty$

The use of the function is to remove negative time valus.

## Value at 0
#caveat 
$u(t)$ value at $t = 0$ is not determined. 

But we can take it as $\frac {1}{2}$ 

## Fourier Transform of Unit Step Function

$u(t) = \frac{1}{2}+ \frac{1}{2}sgn(t)$ 

$\mathcal{F}[u(t)]  = \frac{1}{2}\mathcal{F}[1]+ \frac{1}{2} \mathcal{F}[sgn(t)]= \pi \delta(\omega) + 1/{j \omega}$

# Properties

1) $X(\omega) = X(-\omega)$
2) Magnitude Spectra => Even Symmetry 
	1) $|X| = |-X|$
3) Phase Spectra => Odd Symmetry
	1) $arg(X(-\omega)) = -arg(X(\omega))$

![[Pasted image 20240629001845.png]]
![[Pasted image 20240629002233.png]] 

# Common Fourier Transforms

![[Pasted image 20240629132411.png|700]]

# Rect Function

The FT of the rect function is the sinc function

$rect\left(\frac{t}{\tau}\right) \rightarrow \tau \space {sinc(\frac{\omega \tau}{2})}$

# Duality

Given that $x(t) \rightarrow X(\omega)$

Then, we have

$X(t) \rightarrow 2\pi \space x(-\omega)$

# Function with the same Transform

1) 0 function
2) [[Dirac Delta Function#Impulse Train|Impulse Train]]
3) [[Error Function|Gaussian Pulse]] 



