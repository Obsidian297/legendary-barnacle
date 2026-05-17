# Why do we bother with [[Feedback]]

- A #practical  reason is that we can easily connect an external component to the terminals
- Another reason is PVT variation due to [[Lithography]]. This causes variation in performance 

As seen from [[Control System]], we see that the transfer function is $$\frac{A}{1+A \beta}$$
- Where $A$ is the gain of the amplifier
- Where $\beta$ is the gain of the feedback block

If $A$ is very high, then the transfer function becomes $\frac{1}{\beta}$

# [[Frequency Response]] and Gain

$$A_{v} = \frac{1}{\beta}\frac{1}{1+\frac{s}{\omega_{p}A_{o}\beta}}$$
# Barkhausen's Criteria

This tells us that when $A\beta = -1$, the system becomes unstable 

Remember that we are dealing with [[Complex Number]], so what we actually want to say is 
- $|A\beta| = 1$
- $\angle A\beta = 180 \degree$

The phase and gain margin that we get from [[Bode Plot]] are measured for the Open Loop Gain

For [[Stability]], we want the gain crossover frequency to be less than the phase crossover frequency, ie, $$\omega_{\text{Gain Crossover}}<\omega_{\text{Phase Crossover}}$$

# Comment on Open Loop Stability

The open loop transfer function is always stable.

The instability occurs because we aren't using the [[Amplifier]] in open loop, we use it in closed loop, which is when the poles shift.

Now, the poles shift because of the $k \beta$ term. Use [[Root Locus]] to see how the shifting occurs.

#elab This is why as $k$ increases, the poles shift towards the zeroes.


More phase margin causes a decrease in the bandwidth, and thus, a decrease in the time response.

This also pops up in [[Analog Filter]], where the gain peaking causes selective filtering.

# When is phase margin relevant?

It has been put forward that the $$\text{Phase Margin is only well-suited when small signals are being processed}$$
This is because large signals change the linearity of the circuit

# Frequency Compensation

Here, we will shift the dominant pole closer to DC so that we end up with positive phase margin

# Change to [[Analog Design#I/O Impedance|Impedances]]

The closed loop input impedance changes to $R_{in}(1+KA)$

The closed loop output impedance changes to $\frac{R_{out}}{1+KA}$

