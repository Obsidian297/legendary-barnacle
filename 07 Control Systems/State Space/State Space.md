The state of a dynamic system is the smallest set of variables (called state variables) such that knowledge of these variables at $t=t_0$ , together with knowledge of the input for $t\geq t_0$ , completely determines the behavior of the system for any time $t\geq t_0$

State forms its own [[Vector Space]] of [[Differential Equations]], utilising [[Solution of Matrix]] to analyse the system 

This is helpful in analysis regarding [[Control System]]. Unlike classical control systems, it can solve time variant systems


An example would be a spring mass system, where we just need the velocity and the position of the mass to describe the system

The number of states can be determined by the number of places how energy can be stored.

If energy is dissipated across a part of the system, it will not be represented as a state variable


# Understanding State Space Representation
$$\dot{x} = Ax + Bu$$
$$y = Cx + Du$$

Here, the way the state [[Vector]] changes (ie, $\dot{x}$) is a [[Linear Combo]] of the state vector and the input vectors, and the output is also a linear combo of the state and input vector $u$

- $A$ is a matrix that talks about how the internal states are connected to one another

- $B$ tells us how the inputs enter the system and affect the state

- $C$ tells us how the internal states combine to tell us about the output

- $D$ tells us how the inputs feed towards the output

The state space equation will have $n$ number of state variables, where $n =$ highest [[Differential Equations#Order|order]] of the system

Each differential of the state variables must strictly be in terms of the state variable

#caveat 
The reason why we can take different state variables, but still represent the same state variable is because the [[Eigenvector|eigenvalues]] of the system remain the same.



# Obtaining the [[Control System#Transfer Function|Transfer Function]]

From the state space representation, we can find out the transfer function $G(s)$

$$G(s) = C(sI -A)^{-1}B + D$$

[[Inverse of Matrix]]

# Solving State Space

Given $\dot{x} = Ax +Bu$

Taking the [[Laplace Transform]], shifting the terms and then taking the inverse Laplace, we get

$$x(t) = \underbrace{e^{At}x(0)}_{\text{zero input response}} + \underbrace{\int_{0}^{t}e^{At}Bu(t-\tau)d\tau}_{\text{zero state response}}$$

Where $e^{At} = \mathcal{L}^{-1}[(sI-A)^{-1}]$

## Solving Transition Matrix

We can use [[Taylor Series]] to find out $e^{At}$, ie, $$e^{At} = 1 + At + \frac{1}{2!}A^{2}t^{2} + ...$$ 

## Properties of State Transition Matrix

The state transition matrix $\phi(t) = e^{At}$ shifts the time frame from one point to another

- $\phi(0) = I$
- $\phi(t) = \phi^{-1}(-t)$
- $\phi(-t) = \phi^{-1}(t)$
- $\phi(t_{1}+t_{2}) = \phi(t_{1})\phi(t_{2})$
- $[\phi(t)]^{n}=\phi(nt)$

# State Space of [[Higher Order Linear ODE]]

![[Pasted image 20250217133138.png]]

For a system which has derivatives of the forcing function, use this

$$x_{1}= y - \beta_{0} u$$
$$x_{i}= \dot{x}_{i-1} - \beta_{i-1}u$$
$$\dot{x}_{n} = \beta_{n}u - \Sigma_{i = 1}^{n} \space a_{i}x_{n+ 1 -i}$$
Where

- $\beta_{0} = b_{o}$
- $\beta_{1}= b_{1}-a_{1}\beta_{o}$
- $\beta_{k}= b_{k}  - \Sigma_{i = 1}^{k} \space a_{i}\beta_{k-i}$

![[Pasted image 20250217134419.png]]
