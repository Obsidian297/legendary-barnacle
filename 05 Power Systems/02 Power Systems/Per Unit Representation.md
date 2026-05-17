[[Basics of Solving Circuits#Star Delta Transformation|Star Delta Transformation]]

Line **lags** phase voltage by 30 degrees in star connection

## Star-Star Conversion

![[Pasted image 20250113101349.png]]

## Star-Delta Conversion

![[Pasted image 20250113101407.png]]

#elab 
The reason why $\sqrt{3}$ comes in the denominator is because [[AC#Reactance|Impedance]], and more directly, [[Induction]] is proportional to the square of number of turns 

# One Line Diagram

Point of common coupling, represented by a straight line, is where phases are connected from the active source (generator) to the passive element ([[Power Transmission]]). It is maintained at the same [[Electric Potential]].

Boxes represent [[Switch#Circuit Breaker|circuit breaker]]

[[Power]] specified for a generator is the total 3-phase power of the generator

The voltage specified for a given element of the one line diagram represents the line diagrams

![[Pasted image 20250113104705.png]]

It is cumbersome to analyse this power system network du to the presence of [[Transformer]] as it splits the analysis into two parts.

## High Tension
#elab 
Regarding [[Power Transmission]], high tension refers to the high voltage side.


# Per Unit System

Here, we represent values in a system in a reference to a base unit.

Choose 2 among the 4 quantities to be the base reference (usually Power and Voltage)

- Power (typically of the generator)
- Voltage
- Impedance 
- Current

$$I_{Base} = \frac{\underbrace{(VA)_{Base}}_{\text{total power of the generator (all three phases)}}}{\underbrace{V_{Base}}_{\text{line voltage}}}$$

$$Z_{Base} = \frac{\text{phase voltage}}{\text{phase current}}$$

We use different per units each time the voltage changes, ie, each side of the transformer will have a different per unit.

Using the per unit, we get the following advantages

- Regarding the [[Equivalent Circuit of Transformer]], we can directly add the impedances on the other sides, bypassing the discontinuity they pose in the grid

#elab 
This is possible as power is the same across the entire power line.

## How to PU

1) Find impedances of all the grid components
2) Find the PU base
3) Divide all the impedances by PU

Sometimes the grid components will already be in PU. Make sure that this is the desired PU. Else, find the actual quantity by finding the impedance and then multiplying the given PU valu.

$$PU = \frac{Actual}{Base}$$

### Extra Points

- Sometimes, reactance will be given in percentage. This refers to percentage of total phase voltage dropped in the circuit when the full load current is flowing through it. To solve this, multiply the percentage with the base reactance of the given system and then convert to the new base.
- The given base power will remain constant. The [[Transformer]] will tell us the base voltage

