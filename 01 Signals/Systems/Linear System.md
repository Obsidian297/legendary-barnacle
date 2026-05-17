Linear systems are [[System]] which obeys the condition of linearity, ie, 

1) $f(a+b) = f(a) + f(b)$
2) $f(ka) = kf(a)$
3) Small changes in the input result in small changes in the output

#caveat 

[[Signals]] can't be linear, systems can be,

Signals can't be un/stable, they can be unbounded. Systems can be un/stable.

# Application of [[Span]]

Given a function $f(t)$, we can break it down and apply linearity

We can break it down using [[Fourier Analysis]] or a sum of [[Laplace Transform#Heaviside Function|Unit Step Functions]] and [[Dirac Delta Function]]

$$f(t) = \Sigma_{i = 1}^{\infty} a_{i}g_{i}(t)$$

Which is an application of the span concept

# Time Invariant System

Here, we see that if a time delay of $t$ seconds is applied to the system, the output will also shift by $t$ seconds. Nothing else about the output will change 

Ie, if we have the following

$$
y(t) = x(t) 
$$
Then for time invariant systems


$$
y(t-T) = x(t-T)
$$

Basically, shift the input and output signals by $T$ and check the overlap.
# Dynamic System

A dynamic system is a system whose behavior depends on the previous inputs.

Systems with [[Capacitance]] or [[Induction]] have memory.

#elab 
This can be seen from the fact that those systems depend on the charge of the system at $t=t_{o}$ will depend on the charge at $t = t_{o}^{-}$


# Causality 

A Causal System is a system whose values only depend on the past and present values of the system

A non-causal system is one that depends on the future values of the system.

If the system is causal, that means that [[Derivative]] is defined.

The converse is also tru, whose #application is that if the system can be represented as a set of [[Differential Equations]], we can say directly that it is causal.

Let's be more specific

In general, as system is causal when both of the roots $\lambda_{1},\lambda_{2}$ of its characteristic equation have strictly negative real parts; and it is non-causal when at least one of them has strictly positive real part.
## Why study non-causal systems?

Isn't it a #paradox?

Well, say we are analyzing an [[Electrostatics#Electric Field|Electric Field]]. At $z = z_{o}$, we would also know the charge distribution at $z = z_{o} + h$

While analyzing non-time dependent systems, if it's a non temporal system, we can look at the future values.

Even for temporal systems, if the entire input is pre-recorded, like speech or weather data, we can analyze a non causal system. 

A non causal system can be realized in real time using a system with appropriate time delay

Finally, studying a non-casual system allows us to design optimally.

# Invertibility

This refers to when a system's output can be turned back to the input, ie, there is an injective mapping of each input signal to each output signal.

$f(t) \rightarrow |f(t)|$ is non invertible

If we have an info about the signal, we can invert the output of [[OpAmp with Capacitors#Differentiator|Differentiator]] 

# Zero Input

If the input is 0, the output needs to be  0 for it to be linear. This is a necessary but not sufficient condition for the system to be linear.

IE, if the system has the output as 0 when the input is 0, it need not be linear.

Example is circuit with [[Diode]]



# Incrementally Linear System

Say the input/output relation of a system is 

$y(t) = kx(t)+\lambda$

This doesn't behave as a linear system usually, however, if we have two inputs $x_{1}(t)$ and $x_{2}(t)$, their difference will behave as an linear system.

Example is [[OpAmp with Capacitors#Differentiator|differentiator circuit]]



# Relation with [[Fourier Analysis]]

A linear system will not add frequencies, it'll only scale it. 

## White Noise
#elab 
It is called white [[Noise]] because it is a summation of frequencies over a large range of values.