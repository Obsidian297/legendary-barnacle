Here, we are looking at how to improve the performance of a purely [[Differential Amplifier]] 

Essentially, there are 3 issues with a fully differential amplifier:

1) The common mode output voltage can [[Instrumentation#Drift|drift]] over time
2) There could be a cascade issue through loading
3) The tail current's bias can change, causing an imbalance in the current, which can cause the output voltage to go towards either 0 or VDD

This affects the [[Linear System|linearity]] of the system. 

To fix this, we can use [[Feedback]].

# Resistor Bridge

Using the fact that we can split both the output voltages in the form $VCM \pm VDM$, we can say that the midpoint of the bridge has no differential mode voltage.

If we connect the midpoint to the gate of the load transistors, the system is resistant to changes in the output nodes.

![[Pasted image 20260319225212.png]]
# Buffer Action

The issue with the resistor bridge is that the gain changes, as the large resistance is in parallel.

To overcome this, we can use a [[Feedback#Buffer|Buffer]], which isolates the resistance, allowing the gain to be higher

# Using [[OpAmp]]

If we use an opamp, we can set the gate voltage of the load transistors to be a specific value. This is ideal if the biasing voltage of the tail is changing a lot.