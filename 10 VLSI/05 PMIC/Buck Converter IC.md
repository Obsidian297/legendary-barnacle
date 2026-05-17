Here, we are looking at how to implement [[DC-DC Converter]] in [[Power Management]] IC design

# Buck Converter

![[Pasted image 20260130172016.png|600]]

Ideally, the efficiency of the buck converter is $100\%$

In comparison to an [[LDO]], we see that the maximum efficiency is $\frac{V_{out}}{V_{in}}$

The main issue with implementing these converters is the [[Induction]], which is very bulky.

# Losses in Buck Converter

1. Resistive Loss
	1. The inductor will have some resistance, and therefore, some [[Power]] loss associated with it. There's also the $r_{on}$ of the [[MOSFET]] and the ESR of the [[Capacitance]]. Also, if we use a MOS instead of a [[Diode]], we would need to account for that loss as well
	2. We will use the [[Basics of Electrical Engineering#RMS|RMS]] value
	3. We see that a larger inductance leads to a smaller ripple
	4. Assuming that the ripple is low, we see that the loss is $I_{0}^{2}R_{esr}+DI_{0}^{2}R_{on,p}+(1-D)I_{o}^{2}R_{on,n}$
2. Diode losses in phase 2
	1. In phase 2, we will have the diode loss, which is $V_{drop}I$
		1. Here, we will be using the average value. We used RMS in the copper losses because the square naturally comes. 
3. Switching Losses
	1. This is the switching losses seen from the [[Modelling MOS' Capacitances|parasitic capacitances]]
	2. If the [[Switch]] have 0 resistance, the equation $\frac{1}{2}CV^2$ is still valid. The other $\frac{1}{2}CV^2$ is lost via [[EMWave]]s
	3. The power loss du to switching losses is independent of the Duty Cycle. This is because, when talking about the capacitor energy, it's the event that matters
	4. This will be modelled as $(C_{g,p}+C_{g,n})V_{DD}^{2}f_{sw}$
4. Hard Switching Loss
	1. This is loss caused by the fact that when a MOS transitions, the current doesn't immediately go to the max valu
	2. Look at the [[landing page#Miller Plateau|Miller Plateau]] 

![[Pasted image 20260213173441.png]]

| Synchronous Converter                                                                      | Non-Synchronous Converter                                  |
| ------------------------------------------------------------------------------------------ | ---------------------------------------------------------- |
| Here, a MOS acts as a switch                                                               | Here, we use a [[Diode]] to block                          |
| We have more flexibility regarding the current condition, the load current can be negative | DCM operation has a caveat, the current cannot be negative |
|                                                                                            | Here, we face diode losses                                 |

## Synchronous Converter

Here, we are supplying two clocks to the MOS.

#caveat We could give the same clock to both MOS, since one is PMOS, other is NMOS, meaning that they will never be on at the same time. However, this will lead to shoot-through loss, possibly leading to short circuit.

To compensate, we will use non-overlapping clocks, as seen in [[Sample and Hold Circuit]]

However, this leads to dead-time switching loss. This will be accounted by $\frac{2t_{d}}{T}V_{\text{Body Diode}}I_{o}$

This current flows through the body diode.

This happens because the inductor's current must flow.

## Reverse Recovery Loss

As seen from [[Power Diode]], there's a surge in charge due to the recovery phase. This can cause damage to the switches

# Sizing Dilemma

If we are operating at higher frequencies, we see that switching losses will play a larger role as compared to copper losses. Hence, we would want to lessen the capacitance.

However, if we have both high current and high frequencies, then it is a trade-off, if we increase the size, $R_{on}$ decreases but the capacitance increases

This was covered while discussing the FOM of [[GaN Switches]]

# Closed Loop Buck Converter

To account for the losses, we need to adjust the duty cycle. This is implemented via [[Feedback]]

Here, we will implement the following:
- [[OpAmp]] to act as error amplifier
- [[Comparator]], which will generate the [[Pulse Width Modulation]]
- [[Flip Flops#Latch|Latch]]
- [[Gate Driver]]
- Clock 
- [[Ramp Generator]]

As the error amplifier's input changes from the [[Bandgap Reference Circuit]], the output will create PWM, which will adjust the duty cycle to keep the system in equilibrium.

Trailing edge modulation means that the clockedge will decide the starting point. Here, D's limit is 0, and can be upto T

Low currents, go for leading edge modulation.

# Small Signal Modelling

We'd like to analyse the [[Frequency Response]] of the closed loop buck converter. However, it's important to note that we cannot immediately apply the techniques that we have used in the past, such as [[Bode Plot]]

The closed loop buck converter is not a [[Linear System]], since it is not a time invariant system, due to the presence of switches

Following are the assumptions that we can make to analyse it
1. Averaging, thus, minimising the ripples
2. Linearisation

#elab [[Principle of Superposition]] is not valid here. We cannot superimpose the two times when the inductor is switched ON or OFF. Why?
1. By definition, we can only apply superposition for linear systems. As this is not a linear system, we cannot apply superposition
2. Think about it from an energy point of view, either the [[Induction]] is fully saturated, or its energy is changing

Now, let's look at each component's [[Control System#Transfer Function|Transfer Function]] 

- The [[Pulse Generator]]'s transfer function is $\frac{1}{V_{H}}$
	- This is because the [[Comparator]] just checks when the input voltage is larger than the ramp
- The gate driver's transfer function is $V_{IN}$
- The [[RLC Circuit]]'s transfer function is $\frac{\frac{1}{LC}}{s^{2}+s\left(   \frac{{R_{s}}}{L} + \frac{1}{R_{L}C} \right)+\frac{1}{LC}}$
	- Treat it like [[Analog Filter#Second Differential Equations Order Order Filter|this]]


# Switching Frequency's Value

It is recommended to keep the [[Feedback]] network's pole at least 10 times less than the switching frequency.

This actually comes from the other way around, you want the effects of the switching to register before the compensation network can respond. Else, there's no point of having feedback since it won't be able to register the switches.

Think of it like [[Nyquist Theorem|Sampling]]



