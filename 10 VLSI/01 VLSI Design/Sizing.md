

This refers to how the [[MOSFET]] are sized in a given [[Digital Circuit]]

The following page is made with the following assumptions:
- $\frac{\mu_{n}}{\mu_{p}}=k$
- $|V_{Tn}| = |V_{Tp}|$

We size any digital circuit keeping the [[Inverter]] in mind.
# Why is this important?

We would want the time to charge and time to discharge a [[Capacitance]] load to be the same. Think of it in terms of an [[RC Circuit]]. This means that the currents provided by either side should be the same.

Hence, we need the PMOS and NMOS to provide the same resistance. Hence, they must be sized keeping the mobilities in mind.

Now, we must pay attention to the fact that $$R\propto\frac{1}{W}$$

Basically, if the resistance of a base transistor is $R$, then if a transistor has $\alpha$ times the width, its resistance becomes $\frac{R}{\alpha}$
