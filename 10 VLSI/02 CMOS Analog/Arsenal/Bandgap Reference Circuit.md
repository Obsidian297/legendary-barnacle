
# PVT Invariant Voltage/Current Reference

For making a voltage source, typically, we use a [[Diode|Zener Diode]]

For making a current source, we use a [[Current Mirror]] and then use a very wide diode connected [[MOSFET]] so that the current becomes independent of $V_{ov}$

However, the issu is that [[Electronic Device]] are inherently temperature dependent.

To overcome this, I can sum two opposite temperature dependencies to cancel each other.

I can use one of these 3 devices to handle the temperature variation

- [[Diode]]
- [[Transistor|BJT]]
- [[MOSFET]] in subthreshold

Now, what I will do is I will pass current through a diode, I see that the voltage is $V = \frac{kT}{q}\ln\left( \frac{I_{1}}{I_{0}} \right)$

Now, I will take the difference between another diode's voltage.

Now, I will take the difference between these two, which means that the strong temperature dependence that $I_{0}$ has is eliminated, assuming the current is same through both diodes

$\Delta V = \frac{kT}{q}\ln\left( \frac{A_{2}}{A_{1}} \right)$
$PTAT = 0.086 \frac{mV}{K}$

#elab 
The current is related to the area via the [[Currents in Semiconductor#Einstein Relationship|Einstein relation]]

$$I_{0} = A\left(\frac{Dp}{LpNd} + \frac{Dn}{LnNa}\right)= C\exp\left( -\frac{Eg}{kT} \right)$$


This gives us the CTAT relation: 

$$CTAT = -2\frac{mV}{K}$$

I will connect a [[OpAmp]] between the two branches, putting the resistor branch into positive [[Feedback]]

# How does the circuit work?

We have two currents:

1) The PTAT current
	1) This is derived from the difference between BJT currents
2) The CTAT current
	1) This is derived from the current going through the BJT