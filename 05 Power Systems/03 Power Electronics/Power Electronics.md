These are [[Electronic Device]]s that control/regulate the flow of electrical energy. These are high [[Power]] rated devices.

Very interestingly, the instantaneous input power is not necessarily equal to the instantaneous output power. In fact, the input power could be turned off, but the load would always be connected. 

This indicates that a power electronics system has energy storage devices, ie, [[Induction]] or [[Capacitance]].

There are three broad issues in power electronics:
- Size of system
- Heat Loss
- Efficiency Loss

There are 4 main goals of power electronics:
1) Conversion
2) Voltage control
3) Frequency control
4) [[Protection Circuit]]

# [[Diode]] as a switch

When the switch is turned off, the current reaches a negative maximum, and then it increases to 0, as answered in [[Power Diode]]

This period of it increasing to 0 determines the frequency of operation

# Thyristor

This is a pnpn [[Junction]]. It has the property of blocking both forward and reverse bias.

This device operates through [[Small Dimension Effects#Punchthrough|punchthrough]]

The key point is that it cannot do reverse conduction in any possible mode.

We don't have a controllable way to turn it off, since it only turns off if the forward current is 0. However, we can control when it turns on.

## Gate Turn-Off Thyristor

This is a special type of thyristor which can turn off when 1/3rd of the gate current is supplied

# [[MOSFET]]

MOSFET has the following benefits:
- High switching speed, upto 1MHz

However, it has high internal resistance, because of it has high blocking voltage.

This is best for PWM control.

# IGBT

- This is a voltage controlled [[Transistor]]
- This has incredibly high switching speed

![[Pasted image 20250807085106.png]]

It can only be used between two states: forward blocking and forward conduction mode

# Method of Assumed States

1. Assume a state for each [[Switch]]
2. Analyse the voltages, current in the problem
3. Check if the switch conditions are violated
4. If they are violated, keep going
5. If not, change the switch conditions

Regarding uniqueness of solution, as long as we know the initial state, we can figure out where the circuit will go
# Periodic Steady State

Relates to [[Pulsed Width Modulation]]

Here, du to the constant switching and cyclic operation, we often end up with the same waveform repeating over and over again

We can confirm that the same thing will be happening over and over again if we look at the [[State Space]]

A very heavy handed way to come to this is that if the start and end of the cycle are the same for each cycle, we end up with the same action happening each cycle.

This behaviour can be extended to circuit elements:
- [[Induction]] have 0 voltage across them in PSS
- [[Capacitance]] have 0 current across them in PSS



