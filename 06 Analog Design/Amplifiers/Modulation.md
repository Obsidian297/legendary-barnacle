# Modulation Property

$x(t) \leftarrow \rightarrow X(f)$

Whereas when we modulate, using the [[Fourier Transform]]

$x(t)cos(\omega _{o}t) \leftarrow \rightarrow X(f-f_{o})+ X(f+f_{o})$ 

This allows the high speed communication

This form of Modulation is called Double SideBand

![[Pasted image 20240712123607.png]]


Say that the signal is $cos(\omega_{m})$ the carrier frequency is $cos(\omega_{c}t)$

![[Pasted image 20240713231528.png]]

This is called DSB-Suppressed Carrier

# Demodulation

The typical process for this is just applying modulation once again and then applying a low pass filter

# Amplitude Detection

Here, the envelope on the signal $A$ has to be bigger than the modulated signal's amplitude $m(t)$.

$A + m(t) > 0$

If $m_{p}$ is the biggest mod value of the signal, 

$A \geq m_{p}$

Modulation index $\mu = \frac{m_{p}}{A}$

This means that $0 \leq \mu \leq 1$

![[Pasted image 20240716013104.png]]

## Envelope Detection

This is a simple way to remove the envelope

![[Pasted image 20240716013249.png]]
#caveat 
There is a delicate balance when picking RC.

Having a large value of RC means that information present in the signal gets distorted, think [[Nyquist Theorem]], but having a small valu means that the [[Capacitance]] won't discharge quick enough.

Typically, $\omega_{c}>> 2 \pi max(freq \space transmitted)$


# Transmission

Since both the sidebands contain the same info, it makes sense to only transmit one of them

This is called SSB (single side band) transmission

# Angle Modulation

Here, the info about the important signal is carried in the [[Phase#Phase|Phase]] of the transmitted signal.

$\phi(t) = A cos[\omega_{c}t + k \psi(t)]$

$\psi(t)$ is the output of the [[Linear System]] where the [[OpAmp with Capacitors#Transfer Function|Transfer Function]] $H(s)$ when the input is $m(t)$

If $h(t)$ is the [[Response#Impulse Response|Impulse Response]] of the system, we can do

$\psi(t) = \int_{-\infty}^{t}m(\alpha)h(t-\alpha)d\alpha$

Depending on what $h(t)$ is, we get two different responses

- If $h(t) = u(t)$ we get frequency modulation
- If $h(t) = \delta(t)$ we get phase modulation

## Instantaneous Frequency

This is similar to the concept of instantaneous velocity.

This is just the derivative of the angle function inside $m(t)$

In PM, the insta-freq is $\omega_{c} + k_{p} \frac{dm(t)}{dt}$

In FM, the insta-freq is $\omega_{c}+ k_{f}m(t)$


![[Pasted image 20240716021827.png]]

From this we see that PM and FM are one and the same

## Restrictions on $k_{p}$


