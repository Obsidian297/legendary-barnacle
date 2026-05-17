# Phase

Phase is a quantity that adjusts the starting point .

${\phi} \rightarrow$ negative $\rightarrow$ time delay = most common

$\phi \rightarrow$ positive $\rightarrow$ time advancement = not possible for temporal signals

# Phasor

It is a rotating [[Vector|vector]] (it's not actually a vector, that second component is just used to represent phase) that is used to represent quantities that change w.r.t. time

The same phasor diagram can be used for different quantities with the same frequency.

**Sin component is projected to the y-axis** 

Phasor quantities are represented as 

$A \angle \phi$ 

Where 
- A is the amplitude
- $\angle \phi$ is the angle at the given time


Small_letters(t) are timed domain functions

Capital_Letters(x) are phasors

# Magnitude of Phasor
#elab 
When taking the amplitude of the phasor, we take the [[Basics of Electrical Engineering#RMS|RMS]] valu as we are interested in the [[Power]]

# Phasor Diagram

Here are the steps to ensure an accurate phase diagram

- Set the reference voltage, usually, the **voltage across the load**. We will be taking this as the x-axis (tho axes have no meaning)
- Set the reference current/s
- Set the angle of the reference current using the [[Power#Power Factor|Power Factor]] (lagging means current will angle downwards)
- Work backwards from the circuit
- Apply [[Basics of Solving Circuits]] to figure out phasor relations


## Unity Power Factor Load

This is a purely resistive load, so the power factor is 1

Take current as reference phase.

We will neglect the internal [[Induction]] since that valu is very small.

## Lagging Load

Using the fact that [[vector]] addition is commutative.

