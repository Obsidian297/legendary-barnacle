# Differences between real and idea transformer

1) The core must have no hysteresis or eddy currents. 
2) Magnetization curve must have the given shape
![[Pasted image 20241004234951.png]]
   Notice that for an unsaturated core the net [[Magnetic Circuit|magnetomotive force]] is 0, implying that $N_{p}i_{p} = N_{s}i_{s}$
3) The leakage flux in the core must be zero, implying that all the flux in the core couples both windings. 
4) The resistance of the transformer windings must be zero.

# 3 Phase Transformer

To maximise [[Power Transmission]], we can use a 3 [[Phase]] transformer.

Here is the configuration.

![[Pasted image 20241026194256.png]]

3 Phase Transformer when core is grounded. The Low Voltage side will be placed inside, then the high voltage side. This is due to insulation 
# Polarity

As seen from [[Motional EMF#Lenz Law|Lenz Law]], flux generated will oppose the  cause.

The polarity of the EMF generated depends on the direction of the windings.

This is very important as seen in [[Power Transmission]], since we need to know the phase of the series of transformers.


# Auto Transformer
![[Pasted image 20240920090951.png]]

Think of the AutoTransformer as a [[Induction]] equivalent for a rheostat. It is a circular system, since when current flows, the magnetic flux will be flowing in a circular path, allowing for greater [[Motional EMF#Faraday's Law|EMF generated]].

This is a highly inefficient system as the current has to flow through all the coils.

$BC$ part of the coil acts as the primary and secondary windings.

This can be used as a step up transformer as well, if the input voltage is applied to a smaller amount of the coil.
![[Pasted image 20241005001754.png]]
## 3 Phase Auto Transformer

Here, we connect 3 identical units mechanically.

This can be represented like

![[Pasted image 20240920093853.png]]

IE, [[Basics of Solving Circuits#Star Delta Transformation|Star Connection]]

If the [[Power Transmission|loads are balanced]], there's no need to put a neutral wire. This is because the current magnitudes will be equal and $120\degree$ out of phase, meaning that there will be no current present and the neutral wire will carry no current.

For star connection

$$Z_{Base} = \frac{\text{phase voltage}}{\text{phase current}}$$
## Polarity in AutoTransformer

One side of the transformer acts as the load, that means the other must be the source for the second side.

This is key for determining the direction of the current as seen from [[Basics of Electrical Engineering#Current|here]]


This leads to the dot convention in auto transformers. Wherever the current's increasing at the same time, that has the same dot.

# Communication between the source and the load

If the load of a transformer is increased, this means that more current is needed. More current means that more flux is needed. The source is supplying some flux, which was equal to the flux the load initially had. To make sure that the flux is matched, ie, [[Power]] invariance, the source needs to increase the current it provides.

# Inrush Current

Inrush current is **the high current that a transformer draws when it is first energized**. This current is caused by the sudden change in magnetic flux in the transformer's core, and is proportional to the current flowing through the primary winding of the transformer

MCB vs Earthed Leak Circuit Breaker

Inrush current shouldn't be viewed as faulty current.

# $Dy_{n}$ 

This refers to transformer vector group (specifically not [[Phase#Phasor|phasor]])

$\underbrace{D}_{\text{type of wiring on HV side}} \space \underbrace{y}_{\text{type of wiring on LV side}} \space \underbrace{n}_{\text{tells us if the neutral is grounded or not}}$


- D refers to delta on HV side
- y refers to star on LV side

All transformers in India are $Dy_{n11}$
