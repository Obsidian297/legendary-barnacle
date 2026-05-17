This lecture is about [[Power]] conversion and how we can use [[DC-DC Converter]]s

Initially, [[Transformer]]s were the way to convert one DC value to another. However, due to their large losses and large size, we need to adopt more efficient circuits.

# Slope of switching in a buck converter

When we switch the buck converter on and off, there is a slope between the voltages.

This is because the [[Power Diode]] will have some parasitic [[Capacitance]], which leads to more delay.

# Synchronous Buck Converter

This is a buck converter where we have replaced the diode with a [[MOSFET]]

This has 3 advantages:

1. Reducing diode losses
2. Increased efficiency at lower $V_{out}$
3. The system can be used as both a buck and boost converter

# Conduction Modes

There are 3 types of conduction modes:
1. CCM
	1. If $D>0.5$, this can lead to instability
		1. This is because the [[Core]] saturates, leading to non-linear behaviour
2. BCM
	1. Here, the current in the inductor hits 0 briefly
	2. It is the critical case
3. DCM
	1. Here, there is a phase when the inductor current hits 0
	2. Power transfer is low here

It's important to note that the [[Stability]] criteria changes from CCM to DCM

# Hard switching

This occurs when there is an overlap between voltage and current when the transistor is switching on and off

If we increase the speed at which the voltage or current change, we will decrease the overlap. However, this leads to a lot of [[EMI]] as well as ringing. 

#elab 
This ringing occurs due to switches' parasitic inductances.

In hard switching half bridge MOS applications, the reverse recovery current can destroy the diode.

To handle this, we would like to implement soft switching, when one electrical parameter hits 0.

# High Side Driver

![[Pasted image 20260423234642.png]]

It has the following challenges:
- The [[gate driver]]'s supply capacitors must be big enough to ensure sufficient supply during the high side ON phase, but also small enough to ensure that that charging happens on time
	- This is important during startup, since the high-side capacitor wouldn't be fully charged
- The gate driver must ensure low [[AC|impedance]] even without the supply voltage
	- This is to prevent the switch from erroneously turning ON due to [[Miller Effect]]
- High side supply voltage can become more than $V_{CC}$ as the switching node voltage can be negative

## Reverse Recovery 

In continuous conduction mode, when the low side turns OFF, which means deadtime starts, the body diode conducts with high current. This causes a large amount of [[Charge Carriers]] to be injected into the drift layer, which leads to destruction.

GaN switches do not face this.

# 2 [[Phase]]  Buck Converter

![[Pasted image 20260131115250.png]]

Here, the buck converters operate with same frequency, but have $180\degree$ phase shift.

This reduces the current ripple and allows energy distribution over several inductors.

This is useful for Point of Load conditions, like CPUs or [[Computer Architecture|Processors]], which require high current and low [[Noise]] margins

# Flyback Converter

This is just a buck-boost converter, but the inductor is replaced by a transformer

![[Pasted image 20260131115839.png]]

Due to the parasitic capacitance in the left hand side, we can observe resonant peaks.

- The output voltage range is very variable
- there is a very high breakdown voltage
- when we are using a GaN, there is a reduction in the transformer size

To suppress the parasitic inductance suppression, we can use a [[Protection Circuit|snubber]]

# Which control is preferred in industry

In industry, current control is preferred since the output voltage is variable, which means it's easier to check the peak current than the voltage.

Now, to sense current, we will use a shunt resistor will cause losses. To overcome this, we can use an iGAN, which senses current almost without loss.

# PFC

Current doesn't follow sine input voltage. This has high harmonic content, leading to high power losses.

We must implement [[Power#Power Factor|Power Factor]] Correction. 

To implement this, we can use a Boost Converter

