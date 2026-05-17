Any [[Basic Circuits]] can be modelled using electrical components.

Resistance models a voltage drop.

[[Capacitance]] can be used to model changes caused due to change in electric flux

[[Induction]] models leakages in magnetic fluxes.

## Parasitic Capacitance

#elab 
This is observed when when two [[Conductor]] are kept at different potentials, causing a capacitance effect. This is commonly seen in [[Power Transmission]]

[[Induction|Inductance]] is used to model changes caused due to change in magnetic flux

# Building a Circuit
#onpaper 

Three materials needed to build a circuit
1) Insulation
2) Conductor
3) Magnetic Material (iron core for now)

# Lumped Circuit Model
Lumped circuit model is when we represent a circuit as one smaller circuit made of RLC components

Being able to lump a circuit is something that depends on the frequency of the input and the physical size of the circuit.

This heavily applies to [[Magnetic Circuit]], where the excitation of the core depends on the input frequency.

#elab 
Think of it like this, as the AC input has different voltage valu at different points in time. As the wave needs time to travel, different points in the circuit will have different voltages. 

If the distance between the points in the circuit is a lot, the difference in the voltage will be significant, hence, lumping the circuit would not be a physically appropriate model, as it wouldn't capture the reality of the circuit.

If $l << \lambda \rightarrow$ Lumped Circuit Model

A lumped circuit model will be represented as an [[Differential Equations|ODE]] in time

Else, Distributed Circuit Model, which will be represented as an PDE in time and distance

