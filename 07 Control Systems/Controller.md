PI is equivalent to lag compensator

# Proportional Controller

By adding a proportional controller, the [[Error Signal#Steady State Error|steady state error]] changes

![[Pasted image 20250327104959.png]]


# Integral Control

![[Pasted image 20250327105051.png]]

Usually increasing the integral gain (Ki) will do the following:

1. Increase response speed
    
2. Decrease steady-state error
    
3. Decrease damping (increase overshoot
# Derivative Control

![[Pasted image 20250327105646.png]]

# PID

![[Pasted image 20250327105746.png]]
$$G_{c}(s) = K_{p}(1 + \frac{1}{T_{i}s} + T_{d}s)$$


## Ziegler-Nichols First Method

Here, we use the unit-step [[Response]].

This is used if the plant involves neither integrator nor dominant complex conjugate poles
![[Pasted image 20250409233757.png]]
The S-shaped curve is characterised by 2 constants, delay time L, time constant T

The trasnfer function may approxmated by a first order system with transport lag as 

$$\frac{C}{U} = \frac{Ke^{-Ls}}{sT+1}$$

![[Pasted image 20250409233938.png]]

Here, the PID controller has pole at origin, and double zeroes at $s=-1/L$


## Ziegler-Nichols Second Method

In the second method, it is first set $T_{i}=\infty, T_{d}=0$, and then using proportional control, $K_{p}\uparrow$ to a critical value, at which the system exhibits sustained oscillations, which can be found out using [[Control System#Routh's Stability Criteria|Routh Array]]

![[Pasted image 20250409234235.png]]

Here, the PID controller has pole at origin and double zeroes at $-4/P_{cr}$
# Compensator

When a lead compensator is added, it adds phase margin, improving the transient response.

The [[Root Locus]] moves towards the LHP

If a zero is closer than the [[Singularity|pole]], then it is a lead compensator

## Lead Compensator

Here, zero is closer to origin

- Lead compensator is a high pass filter
- Use the phase addition property of the lead network rather than increasing the gain of the system
- [[Basics of Electrical Engineering#Bandwidth|Bandwidth]] increases, meaning faster [[response]]
- The root locus moves away from the imaginary axis, lowards the LHP

Lead compensator will be in the form of $$G_{c}(s) = \frac{s+z}{s+p} = \frac{s+\frac{1}{\tau}}{s+\frac{1}{\alpha\tau}}$$
The max phase occurs at frequency $\omega_{m} = \sqrt{\omega_{1}\omega_{2}}$, $\omega_{1}=\frac{\omega_{m}}{\sqrt{\alpha}}$

$$\phi_{m}=\arcsin(\frac{1-\alpha}{1+\alpha})$$
If $\phi_{m}$ is more than $60\degree$, use two identical lead networks, each contributing $\frac{\phi_{m}}{2}$. The new gain over frequency will be when the compensated system will have gain = $-10log{1}/{\alpha}$


## Lag Compensator

Here, pole is closer to origin

This behaves like a compensator, and it improves the transient behaviour of the system.

$$G_{c}(s) = \frac{s+z}{s+p} = \frac{1}{\beta}\frac{1+\tau s}{1+s\beta\tau}$$
The pole and zero of the lag compensator should be located substantially lower than the new gain crossover frequency. Therefore, the upper corner frequency should be of the zero.

The compensator pole and zero are chosen sufficiently small. Thus, the phase lag occurs at low frequency region and will not affect the designed phase margin.


# Choosing between Lag and Lead Compensator
## [[Root Locus]]

We can use RL to decide the position of the PID controllers

To meet the specifications, the root loci are reshaped so that they pass through the points where dominant closed loop poles are located.

Adding a pole pulls the RL to the right, which reduces [[Stability]] and increases the settling time 

Adding a zero pulls the RL to the left.

When a system has undesirable transient response, lead compensator is used

When a system has unsatisfactory [[Error Signal]], lag compensator is used

Here are the steps

1) Sketch the uncompensated RLocus
2) Look at the conditions in the problems
3) Intersection of the RLocus with the given condition gives the new dominant pole
4) 
## Bisector Method

Here, we make sure that the angle contribution from the pole and the zero cancel out


| Pole Zero                                                 | Bisector                                     |
| --------------------------------------------------------- | -------------------------------------------- |
| Much easier to do                                         | Does not lead to loss of [[Controllability]] |
| Use if there are many poles, and only 2-3 are signficiant |                                              |
