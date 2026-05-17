Here, we are making an analog circuit where oscillations are generated.

This is caused by [[Feedback in Analog Design#Barkhausen's Criteria|Barkhausen's Criteria]], where negative [[Feedback]] becomes positive and causes marginal [[Stability]]

Typically, we have a 3 [[Singularity|Pole]] system, which gives us enough leeway to hit 180 degrees necessary for oscillation

# Ring Oscillator

We can make a ring oscillator.

Each stage contributes 60 degree of [[Phase]]

In fact, there will be no input in the ring oscillator, it will be driven by the [[Noise in Analog Design]]

$$\omega_{o} = \sqrt{3}\omega_{p}$$
$$A_{0} = 2$$
The startup condition is $|H(j\omega)|>1$, else the oscillations won't start

If we are using [[Inverter]], we need odd number of stages

If we are using [[Differential Amplifier]], we can make an oscillator using even number of stages.

This is effectively an [[RC Circuit]]

The delay is inversely proportional to the charging current.
# Phase Shift Amplifier

Here, we are using a passive [[Analog Filter]]. However, this will never give oscillations, because the gain will be less than 1.

Adding an [[Amplifier]], we ensure that just $\omega_{0}$ gets amplified into marginal instability.

$$\omega_{o} = \frac{1}{\sqrt{ 6 }RC}$$
$$A_{o} \geq 29$$


# Relaxation Oscillator

Here, the oscillations are caused by the charging and discharging of [[RC Circuit]]

The waves generated here will be non-sinusoidal

# FoM

The typical way to judge the quality of an oscillator is by using [[Rectifier#Total Harmonic Distortion|THD]]

- Square Wave: $48\%$
- Triangular Wave: $12\%$
- Sawtooth Wave: $80\%$

