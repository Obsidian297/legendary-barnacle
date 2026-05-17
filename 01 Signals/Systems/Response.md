# Response of a Linear System

#caveat 
This section holds true for [[Linear System]] and incrementally linear system

The response is defined as the output of the system once [[Signals]] have passed through it

Here, we will discuss Single Input, Single Output, but the points stand for Multiple Input, Single Output too

$$\text{Total response} = \text{Zero-Input Response + Zero-State Response}$$

Zero Input Response is the response of the system when the input signal is $f(t) = 0$ for $t \geq 0$. This is where we analyse the initial conditions of the input system

Zero State Response is the response when all the initial conditions of the system are set to 0 and the signal is passed.

#elab 
How does the system generate a response to no input?

While testing the system, we will use a small perturbation, usually either [[Noise]] or [[Dirac Delta Function]], and see how the system handles it.

# Characteristic Equation for a Differential System

This is a system where the input $f(t)$ and output $y(t)$ are related by

$Q(D)y(t) = P(D)f(t)$

Where 

$Q(D) = D^{n} + a_{n-1}D^{n-1} + .. +a_{1}D + a_{0}$

$P(D) = \Sigma_{i=0}^{m} b_{i}D^{i}$

Generally, there is no constraint on $m$ and $n$

#elab 
Practically, $m \leq n$ due to [[Noise]] considerations

# Analysis of Zero Input Response

Zero Input Response is the solution when the input is 0, which means the above equation becomes

$Q(D)y_{0}(t) = 0$

Since the above equation is a sum of derivatives that sums to 0 at any given time $t$, this implies that the derivatives are all in the same form

Assuming $y_{0}(t) = ce^{\lambda t}$ 

We obtain a form identical to [[Homogenous Const ODE with 2nd ODE]] 

We can reduce the equation to give

$$Q(\lambda) = \Pi_{i=1}^{n}\space(\lambda - \lambda_{i})$$

$Q(\lambda)$ is the characteristic equation of system.  The terms *natural frequencies, [[Eigenvector]] and characteristic values* are also used for the solutions to the system.

$e^{\lambda_{i}t}$ are the characteristic modes of the system, and the zero input response of the system is the [[(In)Dependence|Linear Combo]] of these characteristic modes.

#elab 
They are called modes as they are the most occurring.

For $n$ characteristic modes, we will need [[Differential Equations#Initial Value Problem|n auxiliary conditions]] to find the coefficients 

## Eigenfunctions

If $e^{\zeta t}$ is one of the modes of a linear system, when it is inputted in the system, the output will be $\lambda e^{\zeta t}$


## Analysis Breakdown at $0^{+}$ and $0^{-}$

This deals with the concept of [[Limits]].

$0^-$ deals with the system before the input is applied,  hence, the values at 0 and $0^{-}$ are the same.

However, $0^{+}$ is when the input has been applied, which will affect the values of $y$ and its derivatives.

We can infer that the zero input, and therefore the derivatives, will remain same at $0^{-}$ and $0^{+}$, but the same cannot be said about the total response.

# Impulse Response

This $h(t)$ is the response of the system after receiving a [[Dirac Delta Function]] as input.

As $\delta (t)$ creates energy and therefore, initial conditions at $t=0$ and then proceeds to vanish, we can say that the impulse response must be the characteristic modes of the new system.

Therefore, we can say that

$$h(t) = b_{n} \delta (t) + [P(D)y_{n}y(t)]u(t)$$

Where 

- $b_{n}$ is the coefficient of the $n^{th}$ order term in $P(D)$
	- If [[Differential Equations#Order|Order]] of $P(D)$ is less than that of $Q(D)$, then $b_{n} = 0$
- $y_{n}(t)$ is a [[Linear Combo]] of the characteristic modes, with the following initial condition
	- $y_{n}^{n-1} = 1$
	- $y_{n}^{k} = 0$ for all $k < (n-1)$ 

For discrete systems

$h[t] = \Sigma_{-\infty}^{\infty} y[\tau] \delta[t-\tau]$

# Zero State Response

Here, we assume that all the initial conditions are 0

Here, we will express an input $f(t)$ as a sum of [[Dirac Delta Function]]

Using what we learnt in the last section

$\delta (t) \rightarrow h(t)$

$\delta(t - n \Delta \tau) \rightarrow h(t - n \Delta \tau)$

$[f(n \Delta \tau)\Delta \tau]\delta(t - n \Delta \tau) \rightarrow [f(n \Delta \tau)\Delta \tau]h(t - n \Delta \tau)$

Using [[Integral Calculus#Sum of Limits|Sum of Limits]]

$lim_{\Delta \tau \rightarrow 0} \Sigma_{n = -\infty}^{\infty}[f(n \Delta \tau)\Delta \tau]\delta(t - n \Delta \tau) \rightarrow lim_{\Delta \tau \rightarrow 0} \Sigma_{n = -\infty}^{\infty}[f(n \Delta \tau)\Delta \tau]h(t - n \Delta \tau)$


$y(t) = \int_{-\infty}^{\infty}f(\tau)h(t-\tau) d\tau$


This is [[Convolution]]

## Step Response
Derivative of the step response is the impulse response.
## Cascaded System

If we have a system with impulse response $h_{1}(t)$ and another with $h_{2}(t)$, which are both connected to each other, the equivalent system response will be 

$h_{eff}(t) = h_{1}(t) *h_{2}(t)$

## Relation with Causality
#caveat 

- A causal system's impulse response is a causal signal

If the input signal is causal too, then the limits simplify to

$y(t) = \int_{0}^{t}f(\tau)h(t-\tau)d\tau$

## Response Time of Systems

While the impulse lasts for $t \rightarrow 0$, the system will require finite time for its response.

While technically the response lasts for infinite time, the [[Signals#Signal Energy|Signal Energy]] becomes negligible after some time. Let's measure the time required

![[Pasted image 20240628205004.png]]

$T_{h}= \frac{\int_{-\infty}^{\infty}h(t)dt}{h(t_{o})}$

For input signals that take finite time, the total time taken to disperse is given by

$T_{y} = T_{f}+T_{h}$


# Total Response

Total response can be expressed in two ways

- Sum of zero input response and zero state response
- Sum of characteristic modes (called natural responses)$y_{n}(t)$,  and forced response, $y_{\phi}(t)$
	- $Q(D)y_{n}(t) = 0$
	- $Q(D)y_{\phi}(t) = P(D)y(t)$


The second expression is obtained while solving from just a [[Differential Equations]] pov

Forced Response can be found by [[Non Homogenous ODE#Method of Undetermined Coefficients|Method of Undetermined Coefficients]]

Regarding the initial conditions, we can't separate them. We have to consider them together at $t = 0^+$

## Forced Response of Exponential


$e^{\zeta t} \rightarrow \beta e^{\zeta t}$

Where $\beta = \frac{Q(\zeta)}{P(\zeta)}$

This is valid iff $\zeta$ isn't a characteristic root.

This is exactly the [[OpAmp with Capacitors#Transfer Function|Transfer Function]]

$\mathcal{H}(s) = \frac{Output \space Signal}{Input \space Signal} = \frac{P(D)}{Q(D)}$

| Value of $\zeta$                       | Value of forced response                                                                                         |
| -------------------------------------- | ---------------------------------------------------------------------------------------------------------------- |
| 0                                      | C$\mathcal{H}(0)$                                                                                                |
| $j \omega$                             | $\mathcal{H}(j \omega)e^{j \omega t}$                                                                            |
| Sinusoidal Input                       | $\|\mathcal{H}(j\omega)\|cos(\omega t + \theta + \angle \mathcal{H}(j\omega))$                                   |
| If it matches with characteristic mode | Assuming on the number of times it repeats, multiply with appropriate $t$ and solve $Q(D)y_{\phi}(t) = P(D)y(t)$ |
It's important to understand that solving the system using differential equations does give the answer, we are not able to do any analysis based on this method.

