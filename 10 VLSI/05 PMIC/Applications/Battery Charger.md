# Battery Basics

[[Bonding#Ionic Bond|Ionic]] behaviour is the crux of the battery.

When the battery is charging, current is fed into the anode (positive half), which push the cations to go to the cathode.

The electrons flow through the external circuit, and the ions flow in the battery, which complete the circuit.
## Working Range

![[Pasted image 20260408171415.png|599]]

This is the discharge profile of the battery. 

- Initially using the battery will cause a sharp drop in the [[Electric Potential]]
- Then, there is a large region where the voltage is constant, so the battery can be used as a voltage source
- Afterwards, the voltage sharply drops. There is a cutoff voltage, nominally 2V for a 4.6V battery, which is the point after where the battery cannot come back to operating range

## Overall Circuit

The circuit schematic is as following:
- There is a wall plug adaptor, which converts the [[AC]] into the necessary DC voltage
- There will be a battery charger IC
- This is fed into the battery, which is connected to [[Protection Circuit]] 

# Protection Circuit

The battery protection circuit helps to keep the battery safe.

It controls two [[Switch]]es, forming a bidirectional switch, since damage could be caused during charging or discharging phase.

We see an #application  of [[Temperature]] sensing. Here, a [[Current Source]] feeds into a highly temperature dependent resistor. The Protection circuit senses the voltage across the resistor. This is fed to an [[Amplifier]], which is then used to control the switches using a [[Comparator]]

# Battery Charger

## Modes of Charging 

There are 4 steps of charging
1) Trickle Charging
	1) This is done from the cutoff voltage to the edge of the working range
	2) The charging is done very slowly here
2) Precharge
	1) Here, charging is done at higher capacity, it is done to get the battery working at the constant voltage part of the working range
3) Constant Current
	1) Here, charging is done till the end of the working range
4) Constant Voltage
	1) Here, charging is done to reach the full voltage

## Circuit Block Diagram

- We see a [[Buck Converter IC]]
- We also see a processor, which is used to interface with the phone's processor
	- This is used for settings such as the fast charging, battery saver mode etc
	- This interfacing is implemented using some [[Communication Protocol]], such as [[I2C]]

# Advancements in Battery Management

Nowadays, the battery management chips implement the following parameters:
- State of Charge
	- This tells us what charge the battery is at 
	- This is a measurement of the battery's current carrying capacity
- State of Health
	- Over time, the battery's quality degrades. This is due to ions getting trapped

Sensing the voltage isn't a good idea, since the charging and discharging don't follow the same graph. This deviation gets worse with age and degrading battery health. A lookup table is used to figure out what percentage the battery is at 
