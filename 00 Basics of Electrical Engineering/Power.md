# Apparent Power

Apparent power is defined as the product of the voltage and current through the load. This appears as the power if the [[Phase]] angle is ignored.

#caveat 
[[Transformer]] [[Core]] is rated using $V-A$, instead of $W$ like other devices.

This is because we don't know the load attached to the secondary end. If it's an [[Induction]], then the power would be 0, but we are sending $V-A$ to the other side.



# Analysis of Power in [[Electrical Engineering]]

## Purely Resistive Load

Here, there is no [[Phase#Phase|Phase]] difference between the voltage and current through the load.

#application 
In household applications, this is why we operate in the 50-60 Hz, as we won't be able to see the flickering

Unidirectional Power $\rightarrow$ Instantaneous Active Power

Active power = average valu of instantaneous active power

This is tru for purely resistive load.

$p = average[P(t)]$

## Inductive Load

In [[Induction]] systems, we see that the current has a phase shift of $\frac{\pi}{2}$

$v(t) = V_{m}sin(\omega t)$
$i(t) = I_{m}sin(\omega t)$

$p = vi = VIsin(2\omega t)$

# Instantaneous Power

If inst power is unidirectional, it is required as instantaneous active power ($W$)

If inst power is bidirectional, it is referred as inst reactive power (this remains in the electrical power) ($VAR$)




# R-L Load


$V(t) = V_{m}sin(\omega t)$
$I(t) = \frac{V_{m}}{\sqrt{R^{2}+(\omega L)^{2}}} sin(\omega t - \phi)$

$P(t) = V_{m}I_{m}sin^{2}(\omega t) cos(\phi) - V_{m}I_{m}sin(\omega t) cos(\omega t) sin(\phi)$

First term refers to active power, second term refers to reactive power

The power of an R-L system can be shown as the sum of a DC term and an AC term

When an input is applied to a system, the [[System]] will initially try to resist, but it will eventually have a [[Response#Forced Response of Exponential|forced response]] in line with the input. 

When applying AC to an R-L system, we will see exponential decay initially, before we shift to sinusoidal 

# Power Factor

![[Pasted image 20241004225927.png]]
$S = P +Q$

Remember, these are [[Complex Number]]

If it mentioned that it is **lagging**, it means that **current is lagging**

If the current is lagging, that means that [[Induction]] dominates the [[Capacitance]] of the circuit.

Active power is a function of the frequency.
Reactive Power is a function of the voltage.

Power Factor is defined at a particular point
## Input Power Factor

This refers to $$\phi_{i} = \frac{\text{Input Power}}{\text{Input VA}} = \frac{VI_{s_{1}}}{VI_{rms}}$$
- We take the fundament frequency since that is responsible for the power supply
- We taken RMS of the source because this takes account of the distortion

## [[Phase]] Phuckery
$$S = VI^{*}$$

Where $I^{*}$ is the [[Complex Number#Conjugate|Conjugate]]

This is so that the angles get subtracted when we multiply them, allowing $S$'s angle to be the power factor
# Power Vs Energy

The crucial understanding difference between power and energy is that power tells me more about the longevity of the source.

# 3-Phase Power

$$P_{3-\phi} = \sqrt{3}V_{LL}I_{LL}cos(\phi)$$

By increasing the voltage, we have to decrease the current, meaning that heat losses decrease.

# Handling Power Quantities

This section deals with handling 3 phase, phase and line to line values
![[Pasted image 20250127105658.png|400]]

- Default state for voltage is line to line
- Default state for power is 3-[[Phase]]
- Make sure all quantities are of the same nature, ie, if you are working per phase, all should be per phase. This is key in [[Power Lines]]

$$S_{3-\phi} = \sqrt{3}V_{R}I_{R} = 3V_{ph}I_{ph}$$


# Load Fuckery

When we are dealing with voltage sources, we typically think that higher resistances means more load.

However, this is wrong. For a voltage source, our voltage is fixed. This means that more load is drawn when the load resistance is lower.

