$\DeclareMathOperator{\Lagr}{\mathcal{L}}$
Laplace Transform of a function is defined as 
  
$$\mathcal{L}[f(t)] = F(s) = \int_{0}^{\infty} e^{-st} f(t)dt$$ 

$f(t)$ is defined for all $t \geq 0$ 

#misc 
$s$ is actually $a+j\omega$, with $\omega$ having unit $rad/s$ and $a$ having unit $Neper/s$

Bilateral Laplace = $\int_{-\infty}^{\infty} e^{-st} f(t)dt$

#elab 
The reason Bilateral Laplace is used less is because

1) [[Signals]] are usually causal (inbuilt $u(t)$)
2) Inverse Laplace Transform no longer gives unique inverses, check $e^{-at}u(t), -e^{-at}u(-t)$

# Laplace vs Fourier

Comparing Laplace and [[Fourier Transform]], we see that

1) Fourier converts them to frequency domain
2) Laplace can handle functions that change really quickly (unit step, ramp). This is due to the presence of $a$, which makes (most) functions converge. Fourier reflects steady state
   
   #elab 
   
   Exceptions exist, like $e^{x^{2}}$ , since they has a [[Singularity]] that is too strong as $t \rightarrow 0$

## Conversion between [[Fourier Transform]] and Laplace

[[Stability#Connection with Fourier Transform and Laplace Transform|Also Read]]

The expo factor in Laplace $s = \sigma + j\omega$ is very similar to the one in Fourier

However, we can't just directly convert one to another, we need to make sure that the $y-axis$ lies in the [[Taylor's Theorem#Region of Convergence|Region of Convergence]]
# Existence of Laplace Transform

It must satisfy the following growth criteria

$|f(t)| \leq Me^{kt}$  or $|e^{-st}f(t)|\leq M$

If this is satisfied, then $\mathcal{L}(f)$ exists for all $t > k$

Furthermore, we need to check the region where the integral exists, referring to a concept similar to [[Series#Radius of Convergence|radius of convergence]], which pops up in [[Holomorphic Function]], called Region of Convergence. This is where the Laplace Transform exists

# Inverse Laplace Transforms

For the inverse to exist, you need the Laplace Transform to exist in the first place. Check the Region of Convergence

Apply a unit step function depending on the Region of Convergence of the function.

If it's a right sided signal, use $u(t)$, else, $-u(-t)$

Check understanding with finding the following example

$X(s) = \frac{2s+4}{s^{2}+4s+3}$ 

in the following ROCs

- $Re(s)>-1$
- $Re(s)<-3$
- $-3<Re(s)<-1$

## Using [[Residue]]

$$f(t) = \frac{1}{2\pi j}\int_{\sigma - j\infty}^{\sigma + j\infty}F(s)e^{st}dt = \Sigma res(F(s)e^{st})$$


# Common Laplace Transforms

$\mathcal{L}[1] = \frac{1}{s}$

$\mathcal{L}[t^{n}] = \frac{n!}{s^{n+1}}$

$\mathcal{L}[sin(\omega t)] = \frac{\omega}{\omega^{2} + s^2}$

$\mathcal{L}[cos(\omega t)] = \frac{s}{\omega^{2} + s^2}$

$\mathcal{L}[e^{at}] = \frac{1}{s-a}$

$\mathcal{L}[\delta(t)] = 1$



If $\mathcal{L}[f(t)] = F(s)$

Then

$\mathcal{L}[f(at)] = \frac{F(\frac{s}{a})}{a}$

Provided that $a>0$ 

![[Pasted image 20241018101352.png]]
# Linearity of Laplace

![[Pasted image 20240209105328.png]]

# s-Shifting

![[Pasted image 20240209105434.png]]


# Laplace of Derivatives

This can be used to solve [[Differential Equations]]

$\mathcal{L}(f') = s\mathcal{L}(f) - f(0)$

$\mathcal{L}(f'') = s^{2}\mathcal{L}(f) - sf(0) - f'(0)$

Generalising it for $n^{th}$ order derivative

$\mathcal{L}(f^{n'}) = s^{n} \mathcal{L}(f) - \Sigma _{j = 1} ^{n} \space s^{j - 1} \space f^{(n-j)'} (0)$  

## [[Response|Zero Input/Zero State Analysis]]

While solving an ODE using Laplace, we can break down the solution into the zero input and zero state components

The LHS (the differential equation) leads to the zero input component, while the RHS leads to the zero state 

# Laplace of Integration

![[Pasted image 20240220004009.png]]

For accounting the initial conditions, we add a term

$\int_{-\infty}^{0} \space x(\tau) d\tau$

# Heaviside Function

Also called the unit step function.

$u(t-t_{o})$ is 1 for $t>t_{o}$

$u(t_{o}-t)$ is 0 for $t < t_{o}$

![[Pasted image 20240222155716.png]]
$\mathcal{L}[u(t-a)] = \frac{e^{-as}}{s}$ 

$f(t-a)u(t-a)$ shifts the function by $a$ units to the right
# Laplace Method

![[Pasted image 20240209111331.png]]

# Extra Theorem Boyssss
1) $\mathcal{L}[t^{n}f(t)] = (-1)^{n} \space F^{n'}(s)$ 

2) if $\lim_{t \rightarrow 0} \frac{f(t)}{t}$ exists, then $\mathcal{L}\left[\frac{f(t)}{t}\right]= \int_{0}^{s}F(s')ds'$


3) $a$ is the period of the function $f(t)$
![[Pasted image 20240222225237.png]] 

# [[Differential Equations#Initial Value Problem|IVP]] and Laplace

$$x(0^{-}) = \lim_{s \rightarrow \infty} s X(s)$$

This will let us find out initial value, given that $x(t), \frac{dx(t)}{dt}$ can be Laplace transformable 

# Final Value Theorem

$$\lim_{t \rightarrow \infty} \space x(t)= lim_{s \rightarrow 0} \space sX(s)$$ 

Provided that $sX(s)$ has no pole on RHS of S plane, and that $f, df/dt$ are both Laplace transformable

# Step Input

Step input can be represented using the heaviside function

However, it is not equal to DC input, since the DC signal starts from $-\infty$ to $\infty$, which would mean having a different Laplace Transform. Step Input starts from $t=0$













