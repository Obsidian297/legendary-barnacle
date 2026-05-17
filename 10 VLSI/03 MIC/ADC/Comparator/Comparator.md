[[Feedback#Comparator|Refer to comparator]]

The performance criteria of a comparator are

- Resolving capability: input required to make the comparator switch from 0 to 1
	- Generally, we want the resolution be at least 1/4th of the least significant [[Bits]]
	- If our gain is 1000, we can't have more than 8 bits of resolution
- Speed
- Common Mode range: Is the behaviour identical throughout the whole range of the comparator
- Input offset: The switching threshold of the comparator is shifted from the reference input
- Power consumption

There are a few advantages of designing a comparator
- The amplification doesn't need linear amplification
- There is no requirement of ensuring good [[Bode Plot|Gain or Phase Margin]]


Generally, we think of using a high gain [[Amplifier]]. However, this can limit our resolution.

To overcome this, we will use positive [[Feedback]]

The general structure of a comparator is 
- A linear amplifier
- Followed by a [[Flip Flops#Latch|latch]]

However, even this high gain has an issue.

When $V_{in}\approx V_{ref}$, we see that there will be a finite output

We can overcome this [[Noise]] issu by implementing hysteresis, as seen in [[Instrumentation#Hysteresis|instrumentation]]

What we do is that once the $V_{in}$ matches the $V_{ref}$, we can switch to a second threshold, this provides us noise immunity

- We'd like to have a large threshold to give us better noise immunity
- However, too large of a threshold means switching becomes harder

We can modify the [[Inverter]] to the following design
![[Pasted image 20250828154400.png]]

We have essentially superimposed an NMOS inverter, a CMOS inverter and a PMOS inverter

- When the inverter output is high, the trip point of the inverter is made much lower.
- Noise on the input will not be able to take the input voltage lower than this changed value, so the output will not switch again due to noise. 
- So the output will have a single clean transition without glitches due to noise

#elab 
MP3, MN3 are weak transistors, weak refers to their geometry, the length is much larger than the width, the ON current decreases drastically, which means that there is less [[Power]] consumption. We can't reduce the size of 

Unfortunately with hysteresis, the thresholds of switching while going from low input values to high and from high values to low are different, and the reference level to which comparisons are being made is not sharp.

# Kick-back [[Noise]]

This is a phenomenon where due to parasitic [[Capacitance]], the output feeds some of itself to the input.

The $0\rightarrow VDD$ transition causes changes to the input signal

# Cascading Amplifiers

Let's assume we have N identical stages with transfer function $$H(s) = \frac{A_{v0}}{1+s/p}$$

Cascading multiple stages gives us $H(s) = A_{v0}^{N}/(1+s/p)^N$ 

This tells me that at the 3dB frequency, it'll be at $\omega = p\sqrt{2^{1/N}-1}$

This means that we have incredibly high gain, but our bandwidth tapers off very quickly, as seen in [[Analog Frequency Response]]

# Cross Connected [[Inverter]] 

Refer to [[Synchronizer#Metastability|Metastability]]
#comeback Insert the circuit
This is a highly unstable system. Essentially we have a [[Flip Flops#Latch|Latch]]

Treating the circuit as a [[Differential Amplifier]]
- The differential input is $2h$
- The differential output is $2he^\frac{t}{\tau}$
	- Where $\tau = \frac{C}{G_{m}-g_{o}}$
		- $C$ refers to the load
		- $\tau = \frac{\alpha L^{2}}{\mu V_{GST}}, \alpha\approx 4$

An $e^{\frac{t}{\tau}}$ pops up if you slightly perturb it, the capacitor which is fully charged will get more charged

Such comparators which use this property are known as regenerative comparator

The delay for reaching a given differential output voltage is $$\tau_{d}=\tau\ln(\frac{V_{d}}{V_{d-out(0)}})$$

Ideally, we'd want to have a low-gain (typically around 10), fast [[Amplifier]] before the regenerative comparator. This is because the amplifier would have low output impedance

## Relation with [[Small Dimension Effects]]

We can't use this equation all the time, especially when the length is small, which causes velocity saturation.

In which case, we can replace $\tau = \frac{\alpha L}{v_{sat}}$

## Circuit

Here is the circuit, it is a cross-coupled bistable

- The reason we use a [[Current Mirror]] is because if we directly put a [[I2V Converter]], the swing is quite less

## Design Points

- The latch's offset must be an order of magnitude less than that of the input
- The pre-amplifier's gain must be close to 0


# Handling Offset 

#caveat 
It's purely a matter of convenience if we want to use inverting or non-inverting configuration 
## For Inverting Amplifier

- We can connect a capacitor and have it charged to the offset voltage using non-overlapping clocks as seen in [[MIC Assignment 1]]
- Then, using the other clock, we connect the input to the capacitor. The charge on the capacitor's plates shift from $(0, V_{OS})\rightarrow (V_{in}, V_{OS})$
- We will periodically refresh the offset voltage on the capacitor since over time the charge will leak away

## Non-Inverting Amplifier


## Issues

- To correct for offset voltage, we are putting the amplifier in unity gain configuration. This is the worst case for [[Stability]], so we need to take care of the phase and gain margins
- Pole splitting gives stability at the cost of speed
- If the unity gain is less than 1, the stored offset won't actually be fully cancelled, this means that there will be some residual offset
	- This output offset is equal to $GV_{os}/G+1$
		- This is ultimately good if our input is magnitudes greater than the offset
		- Also, the offset is not being amplified

## Output Offset

To account for this, we can do output offset correction

We can do a similar trick as seen in DACs: Charge a capacitor and then subtract that charge

There are 2 issues
- $GV_{os}$ needs to be small, else it will limit the swing
- Also, special care needs to be there for the gain to not saturate the offset voltage at the output side

Essentially, $$GV_{o}<<V_{DD}$$









