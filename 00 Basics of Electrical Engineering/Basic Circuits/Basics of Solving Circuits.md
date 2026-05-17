
# KCL

*Based on Conservation of Charge*

The current entering a junction is equal to the current exiting a junction

# KVL

*Based on Conservation of Energy*

Sum of Voltages across a closed loop is 0

## Using [[MatLab]]

We can use MatLab to solve the circuit.

Using a matrix
# Star Delta Transformation

For Resistors:

![[Pasted image 20231213091823.png]]

For [[Capacitance]]:

![[Pasted image 20231213091846.png]]


# [[Principle of Superposition]]

**It only works for linear circuits.**

Here, we make multiple cases where we neglect the effect of all **independent** sources, both current and voltage. Then, by assigning direction to the current, you can find the net current.

For voltage sources, we short them out, since an open wire has no voltage across it

For current sources, we open the circuit up there, since an open circuit has no current flowing through it



# Thevinin's Theorem

Applying [[Basics of Solving Circuits#Superposition|Superposition]] on 2 halves of a circuit, Circuit A and B

$i = i_{o}+ i_{sc}$ 

Where $i_o$ is the current due $V_{open-circuit}$ with all independent sources in circuit A

And $i_{sc}$ is the current when all sorces in circuit A, $V_{open-circuit}$ is set to 0

$R_{Thevenin}$ is the effective resistance of Circuit A as seen from Circuit B

![[Pasted image 20240115125159.png]]

This leads to the maximum [[Power]] theorem

Max power is transferred when $Z_{load} = Z_{thevenin}^*$, where we take the [[Complex Number#Conjugate|complex conjugate]]



# Nodal Analysis

This handles parallel shunt elements and deals with voltages

This is opposite of mesh analysis, which deals with series elements and which deals with current
# Ways to Solve a Circuit

Once we are comfortable with [[Modelling Circuits]], we can solve the circuit

1) Standard KCL-KVL method
2) [[Phase|Phase]]
3) [[Laplace to Solve Circuits]]

The advantage of using Phasors to solve a circuit is that we can convert the [[differential equations]] for the voltage/current through [[Capacitance]] and [[Induction]].

$L\frac{di}{dt} \rightarrow j \omega L \bar{I}$

$\frac{1}{C} \int i\space dt = \frac{1}{j \omega C} \bar{I}$

However, the massive disadvantage for using phasors is that it is only valid for sin waves. They also only show steady state behavior, not transient behavior

The advantage of the [[Laplace Transform]] is that it is applicable to a much more broader range of functions.

The disadvantage is that that we need the initial conditions to fully solve the circuit