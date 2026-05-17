This is a circuit which has both resistances and [[Capacitance]]

# Behaviour Of Capacitance

Capacitors are charge storing elements.

When there is finite current flowing, its voltage doesn't change instantaneously, but its current can change instantaneously. Slowly the current reduces and charges the capacitor as long as the same distance is maintained. The speed of charging is proportional to the amount of current.

When $t=0$, capacitor can be replaced by a battery that has the same voltage as it.

IE, if the capacitor is uncharged, then it can be replaced by a short.

When $t=\infty$, the capacitor will be fully charged and will maintain its voltage unless there is a path to discharge.

$$i=C \frac{dV}{dt}$$
## Current Impulse

When there is an infinite amount of current, ie, [[Dirac Delta Function]], flowing through the capacitor, the voltage will change immediately

![[Pasted image 20250803191702.png]]


# [[Differential Equations#Order|Order]]

In an RC circuit, the order corresponds to the number of effective storage units

#comeback There was a video that tells about how to find the order 

The order of the circuit is defined with respect to a particular output, the same circuit may be 0 order or 1st order, it depends on where the output is taken from
## First Order Circuit
For a first order circuit, the equation is $$y(t) = y(\infty) + (y(0) - y(\infty))e^{-\frac{t}{\tau}}$$
To find the time constant for a first order circuit, follow the steps below

- Nullify the voltage and current sources
- Find the effective storing component
- Find the equivalent resistance across the effective storing element

The time const of a first order circuit is the negative reciprocal of the [[Singularity|pole]]


