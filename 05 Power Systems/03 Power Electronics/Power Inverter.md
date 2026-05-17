This convert DC into [[AC]]

# Single [[Phase]] Inverter

- $V_{0, rms} = V_{d}$
- $V_{0} = \Sigma_{n=1,3,5\dots}^{\infty} \frac{4V_{d}}{n\pi}\sin n\omega t$
- $V_{o,1} = 0.9V_{d}$
- THD = 48.34%

We can implement this using [[Pulse Width Modulation]]

# Three Phase Inverter

There are two ways to implement a three phase inverter, using 180 degree separation or 120 degree 
![[Pasted image 20251120040746.png]]

## 180 Degree Separation

![[Pasted image 20251120040830.png]]

![[Pasted image 20251120040950.png]]

![[Pasted image 20251120040932.png]]

## 120 Degree Separation

This is preferred since there is no time when 2 branches are shorted, ie, it is a  lot more stable

![[Pasted image 20251120041024.png]]

![[Pasted image 20251120041050.png]]


![[Pasted image 20251120040716.png]]

# Current Source Inverter

When the inverters are fed from voltage sources the load current changes because of the [[Induction]]. 

Free wheeling [[Diode]] can be used for better [[Power#Power Factor|Power Factor]]


In a current source inverter, the input behaves like a current source. This causes the output current to be constant irrespective of the load.

![[Pasted image 20251120042703.png]]

![[Pasted image 20251120043156.png]]

![[Pasted image 20251120043207.png]]

# Handling [[Induction Motor]]

The amplitude of the line to line voltages is 0.78Vdc

When using [[Pulse Width Modulation]], we will try to do the following

![[Pasted image 20251120051432.png]]

There are 4 issues

- [[EMC]]
- Switching losses for higher switching frequencies
- Reduced utilisation of voltage by the motor
- As m =1 narrow pulses near centre appear. Such pulse are to be blocked as they do not meet device on/off time requirements.
## Hysteresis Control

Also called bang-bang control, we employ [[Instrumentation#Hysteresis|Hysteresis]]

![[Pasted image 20251120091001.png]]
![[Pasted image 20251120091047.png]]

We have the following Advantages
- Excellent dynamic [[response]]
- Cheap to implement

However, there are some issues:

- Large steady state current ripple
- Variation of switching frequency
- It is an open loop [[Control System]], which means there is no way to create zero-voltage [[Vector]]. This means that the switching frequency increases at lower modulation index and the signal will leave the hysteresis band whenever the zero vector is turned on.
- The modulation process generates subharmonic components

# Space Vector PWM

In this method, we treat the voltages as a [[Phase#Phasor|phasor]], upon which we transform the switches into a new stationary [[Vector Space]]

We will have a 3x1 vector which contains either 0 or 1, which means the bottom [[Switch]] is ON, or the top switch is ON

Now, we apply the following transformation

$$\begin{bmatrix}
V_{d} \\
V_{q} 
\end{bmatrix} = \frac{2}{3}\begin{bmatrix}
1 & -\frac{1}{2} & -\frac{1}{2} \\
0 & \frac{\sqrt{ 3 }}{2} & -\frac{\sqrt{ 3 }}{2} 
\end{bmatrix} \begin{bmatrix}
V_{an} \\
V_{bn} \\
V_{cn} 
\end{bmatrix}$$

$$|{V_{ref}}| = \sqrt{ V_{d}^2 +V_{q}^2}$$

$$\alpha = \arctan\left( \frac{V_{q}}{V_{d}} \right) = \omega_{s}t$$

There are 2 zero vectors, $\begin{bmatrix}0 & 0 & 0 \end{bmatrix}, \begin{bmatrix}1 & 1 & 1 \end{bmatrix}$
