Think of it as the discrete version of [[Laplace Transform]]

Say we have a [[Linear System]], who has [[Eigenvector]] of $e^{j \Omega n}$, which means that the [[Response]] is $\lambda e^{j \Omega n}$

We can represent this as $z^{n}=r^{n}e^{j \Omega n} \Longrightarrow z = re^{j\Omega}$

Making $r \rightarrow \infty$, we go from covering just a [[Unit Circle]] to covering the entire [[Stability#S Plane analysis|S plane]]. In discrete time, we will be calling it Z Plane.

Z Transform is defined as 

$$X[z] = \Sigma_{-\infty}^{\infty} \space x[n]z^{-n}$$

The inverse Z Transform is defined as

$$x[n] = \frac{1}{2\pi} \oint \space X(z)z^{n-1}dz$$




# [[Laplace Transform#Existence of Laplace Transform|existence]] of Z Transform

![[WhatsApp Image 2024-10-23 at 10.54.17_d7ee6a33.jpg]]

IE, the sum should converge.

For an $x[n]$, z-transform exists if
$\Sigma_{-\infty}^{\infty}|x[n]r^{-n}|<\infty$


## [[Laplace Transform#Heaviside Function|unit step function]] in discrete time

In continuous time, $u(-t)$ ends at 0. 

However, in discrete time $u[-n]$ ends at $n=-1$

# Common Z Transform

![[Pasted image 20241023110034.png]]

## Technique for Inverse Z Transform

While can use [[Partial Fraction Decomposition]], often times, this leads the answer to not start at $n=0$

So, we will multdiv by $z$ to obtain a causal function
# Z Transform Properties

![[Pasted image 20241030104728.png]]

![[Pasted image 20241023110337.png]]

## Time Reversal

$x[-n] = X(\frac{1}{z})$

## Accumulation

If $x[n] \rightarrow X[z]$

Then 

$\Sigma_{-\infty}^{n}x[p] \rightarrow \frac{z}{z-1}X[z]$  
# [[Laplace Transform#Existence of Laplace Transform|Region of Convergence]] of Z-Transform

- ROC of $X[z]$ is a ring centred about origin, bounded by poles or $\infty$
- ROC will not contain poles
- If $x[n]$ is of finite duration, ROC contains the entire $z-plane$ except possibly $z=0$ and/or $z=\infty$
- If $x[n]$ is right sided, $|z| = r_{o}$ is in ROC, all values for which $|z|> r_{o}$ will also be in ROC
- If $x[n]$ is left sided, $|z|=r_{o}$ is within ROC and all values for which $0<|z|<r_{o}$ will also be in ROC
- If $x[n]$ is a 2 sided sequence, ROC will be an annulus

Z Transform has its ROC in the form of rings, while Laplace has it in the form of strips.

If $r=1$, Z Transform transforms to [[DTFT]] provided that $|z|=1$ lies in region of convergence


$H(z) = \frac{Y(Z)}{X(Z)}$

This is akin to [[OpAmp with Capacitors#Transfer Function|transfer function]]. We call it System Function

# [[Stability]] 

A [[Linear System]] can be analysed using the Z Transform

Firstly, $H(z)$ is only stable if $|z|>1$, which means it exists on or outside the [[Unit Circle]]


![[Pasted image 20241118111509.png]]

Now, based on the location of the [[Singularity]] of the transfer function, we can comment on the stability

- Function is asymptotically stable if all the poles lie inside the unit circle
- Marginally stable if a simple pole lies on the unit circle
- Unstable if there are poles outside the unit circle or on it
- If there are no poles, then the ROC is the entire plane

# [[Signals#Causality|Causality]]

Causality can be determined by which portion of the ring the Z transform of [[OpAmp with Capacitors#Transfer Function|transfer function]] 

- If it's the inner most, it's anti-causal
- If it's the middle one, it's non causal
- If it's the outermost, it's causal
 
# [[Differential Equations#Initial Value Problem|Initial Value]] of Z Transform

![[Pasted image 20241122100530.png]]

# Final Valu Theorem

![[Pasted image 20241122101320.png]]

# Finding first $n$ terms

Here, we'd want to convert the Z transform into a series of $z^{-n}$, which allows us to convert it into a set of [[Dirac Delta Function]]

This can be done by dividing the System Function

# Some common [[Control System#Transfer Function|Transfer Functions]]

## Integrator

![[Pasted image 20251115112857.png]]

## Differentiator

![[Pasted image 20251115114914.png]]


