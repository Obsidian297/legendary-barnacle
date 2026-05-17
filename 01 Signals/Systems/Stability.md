Here, we will look at the stability of the [[Response]] of [[Linear System]]

There are two types of equilibrium:
- Stable Equilibrium
- Unstable Equilibrium 

Mathematically, stable systems are ones that satisfy the following

1) Continuous systems should be absolutely integrable
2) Discrete systems should have [[Convergence|convergent]] sum


If the [[Response#Characteristic Equation for a Differential System|Characteristic Modes]] of the [[Linear System]] tend to 0 as $t \rightarrow \infty$, it is asymptotically stable

If the modes are unbounded, even one of the modes, then it is unstable.

If there is a finite bound to the modes, then the system is called marginally stable.

This is beautifully seen using [[Complex Number]]

#geomean 

![[Pasted image 20240628203448.png]]

Marginally bounded systems are when the modes lie on the imaginary axis, ie, modes are of the form $e^{j \beta t}$

# Analysis for Bounded Inputs

A small change in input in a stable system should provide a small change in the output.

However, in an unstable system, a small change in the input will cause massive perturbations in the output.

Importantly, for a marginally stable system, the output is unbounded for some bounded input, leading to the concept of **BIBO**, bounded inputs, bounded outputs

BIBO systems lack [[Linear System#Dynamic System|memory]]
# Application of Marginally Stable System

These are seen in oscillators, where they generate a signal without external input, making oscillators zero-input devices.

These will generate a sinusoidal.

Thus, the equation for the oscillator will be 

$(D^{2}+\omega_{o}^{2})y(t)= f(t)$


# S Plane analysis

Here, we are analysing [[OpAmp with Capacitors#Transfer Function|transfer function]], [[Laplace Transform]] and [[Complex Number]]

$$H(s) = \frac{Y(s)}{X(s)}$$

Zeroes are when the numerator is equal to 0. 

[[Singularity|Poles]] are when the denominator is equal to 0.

# Region of Convergence

Poles cannot be a part of [[Taylor's Theorem#Region of Convergence|Region of Convergence]] at all. 

Zeroes effect the shape of $H(s)$ but do not impact the ROC

If we have two [[Signals]], their ROC will be their intersection


# Connection with [[Fourier Transform]] and [[Laplace Transform]]

As $s = \sigma + j\omega$

We are tempted to say

$\mathcal{L}[x(t)] = \mathcal{F}[x(t)e^{-\sigma t}]$

However, this is only true of the $j\omega$ axis is included

This tells us that the Fourier Transform only exists if the ROC includes the axis.

Thus, we can say that if ROC doesn't include the $j\omega$ axis, it implies

- Unbounded signal
- Unstable transfer function

# [[System]] Stability

Sufficient conditions are 

- $x(t)$ should be continuous
- $\int_{-\infty}^{\infty}|x(t)|e^{-\sigma t} dt < \infty$

There are many types of stability

- Marginal
- Unstable

- If all the roots of the characteristic If all the roots of the characteristic equation have negative real parts, the equation have negative real parts, the system is system is stable. 
- If any root of the characteristic equation If any root of the characteristic equation has a positive real part or if there is a has a positive real part or if there is a repeated root on the repeated root on the jw-axis, the system axis, the system is unstable unstable. 
- If the condition (i) satisfied except for the presence of one or more non repeated presence of one or more non repeated roots on the jw axis, the system is marginally stable
# Pole Zero Cancellation

#application 
Here, we add a zero, cancelling with the denominator. 

This is not used due to needing the exact value to cancel the pole.


