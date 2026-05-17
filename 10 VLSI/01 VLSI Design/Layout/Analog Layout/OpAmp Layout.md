# Schematic

Here, we begin designing a [[OpAmp]]: [[Differential Amplifier]] followed by a [[MOSFET Amplifier|Common Source Amplifier]]

As discussed in [[Analog Layout Overview]], we first identified the matched pairs, which are 
1. The bottom transistors, which are used for biasing 
2. Input Transistors
3. The top transistors

## [[Current Mirror]] [[Layout]]

So here, we have three transistors
- Each has width 8u and 2 fingers
	- Each MOS has 2 fingers, which ensures having 2 splits
	- This is useful to combat STI Stress Effect and [[Well Proximity Effect]]
- The MOS used for biasing has multiplier = 1 (A)
- The tail [[Current Source]] has multiplier = 2 (B)
- The common source' NMOS has multiplier = 4 (C)

This sort of structure is like a [[DAC|Current DAC]]

So here, if we look at the split, we have a 2:4:8 split

We settle on the `CC BB CC AA CC BB CC` pattern for the following  reasons:
- Interdigitation
- **The biasing MOS is in the centre**
- Common Centroid
- Checkout Dispersion in Analog Layout


Now the common gate connection shouldn't be made using poly, since the resistance would cause change in gate voltage. Consider putting the poly path in the start so that the resistance applies to all of them, instead of having increasing resistance for each subsequent stage.

To connect the gates, use a metal contact.

We will make use of via stacking, where we have a Poly->M1, stacked on top of a M1->M2 

Make sure overhang is removed, some foundries do not comply 

## Input Transistor Layout

So here, we are using both [[MOSFET Layout]] tech, interdigitation and common centroid.

The important part here is planning out the routing properly
- Think about what connections need to be made around the whole circuit
- Make the larger tracks before, then shift to individual connects


# Final Attempt

## Tail Transistors

- Passed LVS
- Got the following error in DRC
![[Pasted image 20260422032720.png]]

Need to see if this is problematic, else will move ahead
![[Pasted image 20260422032810.png]]

Might need to change the PR boundary

## Tail Transistors

Same error popped up, the DUMMY error

