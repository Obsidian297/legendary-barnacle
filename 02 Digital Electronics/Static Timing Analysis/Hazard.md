#practical 
When checking for hazards, go for 1 input change at a time.

There are two types of testing

- functional testing
	- Checking if the output is correct
- timing testing
	- Checking if the system's timing is correct


Hazards are errors that pop up in [[Digital Circuit]]

![[Pasted image 20250222091318.png|700]]

Static hazards often pop up in circuits that are series of ORs followed by ANDs (or vice versa) where the $\textbf{complement of a common input signal}$ is fed into them, like [[MUX]].

Static hazards aren't able to be replicated if you are running 0 delay

# Covering for Static Hazards

We can add redundancy, by adding a set of gates whose output takes care of the static hazard.

Look at $f = AB +A'C$ and its [[Karnaugh Maps]]

We will see that if we assume the NOT gate's delay is much larger than the AND gate's, we can see a simulate a static hazard. Setting the initial conditions to 111.

If A goes from 0 to 1, then we see that the output will temporarily go to 0 and then to 1.

By adding $BC$ to the final OR gate, the output is covered, handling when $A:1\rightarrow0$

# Dynamic Hazard

For a circuit to have a dynamic hazard, there must be a static hazard, and a single input must go to at least 3 places.



