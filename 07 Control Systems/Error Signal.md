In [[Control System]], errors can pop up due to a variety of factors, like physical damage, sudden impulse, etc

Error [[Signals]]  = Output Signal - Input Signal

Type of a system is how many integrators (ie, how many s in the denominator) are there

Error is defined for the open loop gain.

# Steady State Error
$$e_{steady \space state} = lim_{t\rightarrow\infty}e(t) = lim_{s\rightarrow 0} sE(s)$$

The final term is a property: [[Laplace Transform#Final Value Theorem|FVT]]
# Static Position Error

$K_{p}$ is the static position error, defined as 

$$K_{p} = lim_{s\rightarrow 0}G(s) = G(0)$$


For a type 0 system, $K_{p}$ is finite, else, it is infinite

$$e_{ss} =  \underbrace{\frac{1}{1+K}}_{type\space0} $$

Else, it's 0

# State Velocity Error

$$K_{v}=lim_{s\rightarrow0} sG(s)$$

![[Pasted image 20241218233550.png]]


It is generally desirable to increase the error constants, while maintaining the [[Frequency Response#Transient Analysis|transient analysis]] within an acceptable range

However, adding multiple integrators causes [[Stability]] concerns

![[Pasted image 20250213102343.png]]


