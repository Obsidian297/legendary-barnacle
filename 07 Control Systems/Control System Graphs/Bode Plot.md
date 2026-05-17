This gives us 2 graphs, one of magnitude vs frequency, and other of phase vs frequency

It has a logarithmic scale for frequency



# Margin
This tells us how much change can occur before the system's [[Stability]] goes for a toss



The system will be unstable when the gain of the closed loop system becomes infinity

Ie, $G(s) = -1$

This means, $\underbrace{|G(s)| = 1}_{0dB}, \angle{G(s)} = -180\degree$

This will be our margin

## Gain Margin

Increase in gain moves the magnitude curve up without changing the phase 

Gain margin is the gain needed to add at the frequency when the phase hits $180\degree$

It's the reciprocal of the gain at the phase crossover frequency


## Phase Margin

Phase delay only affects the phase plot

This is the amount of additional phase lag at the gain cross over frequency (ie, the frequency when the gain is 0) to bring the system to the verge of instability.

$$\gamma = 180 + \phi$$
Where

- $\gamma$ is the phase margin
- $\phi$ is the phase angle of the open loop transfer function at gain cross over frequency

The gain cross over frequency is the frequency at which $|G(j\omega)|$, the magnitude of the open loop gain is unity

# Phase and Gain Margin

Given the stability conditions of the system, ie, $1+GH=0$, which when broken down using [[Complex Number]], 

$$|GH| = 1$$
$$\angle{GH} = -180\degree$$

The frequency at which the plot crosses te [[Unit Circle]] is called the phase crossover frequency.

The gain at which the phase is $-180\degree$ is called the

Phase margin refers to the amount of additional phase lag at the gain cross over frequency to bring the system to the very of instability, ie, hitting $(-1,0)$

Phase margin = 100 x damping ratio

Similarly, there is gain margin, which is the reciprocal of the gain when phase is $-180\degree$

# Magnitude Plot

We will break the [[Control System#Transfer Function|transfer function]] using log, and then create a table like such
![[Pasted image 20250404003856.png]]

Each zero will add 20dB/decade, each [[Singularity|pole]] will add -20dB/decade

# Phase Plot

We will make a table, calculating the values at set angular frequencies

