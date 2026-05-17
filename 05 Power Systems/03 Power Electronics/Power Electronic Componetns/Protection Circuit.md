These circuits are designed to protect [[Power Electronics]] from blowing up

This is part of the Isolation series
# [[Thyristor]] control

Here is a typical driver for an SCR: 

![[Pasted image 20260207124923.png]]

A measured amplitude and time for the current pulse is needed to trigger the SCR into conduction 

- The pulse doesn't actually drive the SCR
- The pulse feeds into a [[Transistor]], which activates current from the actuating supply
- This gets fed into a [[Transformer]], which then feeds the SCR
- There is a freewheel across the primary using a [[Diode]] and Zener
- There is a diode on the secondary to protect the gate from reverse voltage

# Opto-Coupler

Here, we use a [[Photodiode]] with a latch across the SCR

# Single Pulse Phase Control

Here, we use an [[RC Circuit]] to trigger the SCR

We will make sure to have a path for the SCR to discharge
## Full Wave Phase Control

Here, we use [[Power Diode]] to form a full wave [[Rectifier]], and then use just one SCR.

This gives the following benefits:
- We are making full use of the thyristor instead of using half of each of the thyristor pair
- We are getting the desired control from the thyristor

# Thyristor Protection Circuit

- Blocking Voltage Capacity
- Current Rating
- Rate of rise of current
	- When the SCR starts conducting, there needs to be a certain rate of rise of the current. 
	- If it's too high, the localised heating will destroy the thyristor
	- To avoid the sharp rise, we will include an [[Induction]], a very small one, so that the rise is slowed down
- Rate of rise of voltage
	- If the rate of change is high, the thyristor might accidentally get turned on
	- To avoid this, snubber circuits are used, which can prevent this.

## Designing the snubber

- First, use the di/dt limit to get inductance 
- Then, use the the dv/dt limit to get the snubber resistance
- Now, use the following relation $R_{S} = 2 \zeta \sqrt{ \frac{L}{C_{S}} }$ 

# Fuse

The fuse needs to have a smaller time constant than the thyristor

