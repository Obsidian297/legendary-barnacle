 Refer to the [[Common Diode Circuits]], [[Circuits with Diodes]]

Here, we are converting [[AC]] to DC.

We are using a [[Capacitance]], as it acts as a low pass voltage [[Filter]]

The goal of a rectifier is to reduce the ripple as much as possible, given by the formula $$C=  \frac{\pi-\alpha}{\pi}\frac{2P_{o}}{2(V_{m}^{2}-V_{i }^{2})f_{v}}$$

Two points:
- the current only flows between $V_{i}, V_{m}$
- If there is too high current, [[Core#Harmonic Analysis|total harmonic distortion]] occurs

# Harmonic Current

Here, we perform [[Fourier Analysis]] of the waveform.

$${I_{s}}_{n}= \frac{2}{\pi}\int_{0}^{\pi}I_{d}sin(n\omega t) d(\omega t) = \frac{4 I_{d}}{\pi n}$$

## Lowest Order Harmonic

The lowest order harmonic, ie, $n=3$, is the most damaging harmonic due to the following reasons

- It has the highest amplitude among all harmonics
- Its frequency is the closest to the fundamental frequency, which makes developing a [[Filter]] hard

## Total Harmonic Distortion

$$THD = \frac{\sqrt{{{I_{s}^{2}}_{RMS}}-{{I_{s_{1}}^{2}}_{RMS}}}}{{I_{s}}_{1}}$$

Here
- $I_{s}$ is the input current
- $I_{s_{1}}$ is the input current's fundamental frequency
# Output [[Capacitance]]

If the capacitor is too small, poor voltage regulation occurs

If the capacitor is too large, 
- charging current becomes narrower and larger
	- Think of the basic capacitor relation: $Q=CV$, take the [[Derivative]]. Higher capacitance means more current
- More cost
- Poor [[Power#Power Factor|power factor]]

## Ripple

$$\Delta V_{ripple}=V_{m}-V_{i}$$

The ripple factor is defined by $$\frac{\sqrt{V_{rms}^{2}-V_{avg}^{2}}}{V_{DC}}$$

We define a term $\alpha$, which is the part of the cycle
$$\alpha = cos^{-1}{\frac{V_{i}}{V_{m}}}$$

## Designing this circuit

The power gained by the capacitor in charging is equal to the energy supplied to the load by the capacitor.

- We multiply by $\frac{\pi-\alpha}{\pi}$ because that is the percentage of the cycle the capacitor is dischargin
- We multiply by $\frac{T}{2}$ because we are dealing with rectified wave, whose period is $\frac{T}{2}$


# Effect of Source Inductance
$$cos(u) = 1-\frac{\sqrt{2}\omega L_{s}I_{d}}{ V_D}$$

This causes commutation, which takes a bite out of our input wave


# Efficiency of Rectification

$$\eta = \frac{P_{o_{DC}}}{P_{o}}$$

This is derived from the fact that the goal of rectification is take [[AC]] and convert it into DC

# Transform Utilised Ratio

This refers to how much of the [[Transformer]]'s ratio we used
$$\frac{P_{DC}}{\text{Input V-A}}$$

# Misc

- 3-Phase DC value is $V_{DC}= 1.35 V_{LL} cos\alpha$
- 1-Phase DC value is $V_{DC} = 0.9 V_{M}cos\alpha$
- Power reversal can only happen if the polarities are reversed
- When power is reversed, take special care of how the [[DC Motor]]'s back EMF will play out