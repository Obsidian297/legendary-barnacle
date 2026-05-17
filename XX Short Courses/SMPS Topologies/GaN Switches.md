When talking about [[Power Electronics]], we have a common figure of merit:

$$\text{BFOM} = \frac{\text{(Breakdown Voltage)}^2}{\text{Specific On Resistance}}$$

- Breakdown voltage is the maximum voltage that the device can block when it is [[Switch|OFF]]
- Specific On Resistance is defined as the resistance per unit area when the device is fully turned ON
	- The reason we care about the area is because a smaller area is more preferred
- However, there is an issu, for high frequency applications, the losses due to [[Capacitance]] need to be accounted for. $$\text{FOM} = R_{on}Q_{gate}$$
	- This was covered [[Buck Converter IC#Losses in Buck Converter|here]]. 
	- This FOM is essentially multiplying the conduction losses with the gate losses, checking at which frequency (or loading condition) the charge losses become more than the conduction losses

# LDMOS

This is an [[Electronic Device]] where the structure of [[MOSFET]] has been modified to be planar and lateral. It is single directional.

Very interestingly, these MOS need to work in the linear region, since we need the $R_{on}$ to be low.

The unique thing about the LDMOS is that there is a large [[Currents in Semiconductor#Drift|Drift Region]] between the gate and the drain. This helps increase the off resistance as well as the blocking voltage.

The breakdown voltage is limited to 50V.

In discrete structures, we have a vertical power MOS. Infineon has a unique vertical MOS called the COOLMOS, which has $p$ pillars that extend from the source almost all the way to the drain. This has low $r_{on}$ and low capacitive loss.

# Issues with MOS

There is a strong body [[Diode]], which causes brief reverse conduction of current

## Hard Switching

A common way to test the switching capabilities of the MOS is to load it with [[Induction]], which has a freewheeling diode.

The voltage across the MOS will remain VDD until the full current is discharged through the inductor. The gate voltage remains constant until a point (this is due to Miller Clamp, which is caused du to current flowing through the [[Modelling MOS' Capacitances|parasitic cap]])

We see how in [[Common Diode Circuits#Rectifiers|rectifier]] circuits, due to the current passing through the body diode can cause the [[Ground]] to bounce

# GaN Switches

This is much faster and more tolerant to high voltage.

It also has higher operating temperature

If there is a faster switching speed, we can use a much cheaper system, since the L/C needed is much less

The great thing about GaN is that we can create bidirectional switch.

GaN is an intrinsic semiconductor. It generates an [[Electrostatics#Electric Field|electric field]] using [[Polarization]]

## Device characterisation
- There is no doping, the [[Charge Carriers]] move because of AlGaN interaction with GaN
- The substrate is usually GaN to avoid the [[Piezoelectric Effect]]
- The [[landing page#Miller Plateau|Miller Plateau]] plays a role in its behaviour

## Driving the MOS

- We could cascode the GaN to drive the Si switch
	- However, we aren't really using the GaN to its full potential
- We could put a driver
	- However, this would need to be regulated with the source of the GaN


Infineon's solution is to form a [[Schottky Diode]] in the MOS.

Gan has the following behaviour:
- Low threshold voltage (1.5V)
	- Due to the low voltage, it is susceptible to a false turn on du to high $\frac{dv}{dt}$ 
- Low gate capacitance
- No body diode
	- While this leads to less EMI, the absence of the body diode means that the conduction losses are quite high. This means that the dead time must be very less
- Dynamic Rds
	- After every cycle, the Rds increases because the [[Charge Carriers]] are trapped due to two reasons
		- High electrical fields
		- Thermal losses
	- This can cause an increase of 2-8 times of the Rds
- Reliability during aging



