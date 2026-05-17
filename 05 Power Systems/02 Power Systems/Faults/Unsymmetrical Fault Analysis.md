Here, unlike [[Symmetrical Components]], we assume that 

- the fault current is much much higher than the [[Phase]] current
- No load operation before the occurrence of fault at F
- Positive [[Sequence]] voltage, of all synchronous machines ill be identical and well be equal to the pre fault voltage at F

I will be using [[Basics of Solving Circuits#Thevinin's Theorem|thevinin's theorem]] to create the circuits for each sequence

Since all symmetrical components is $\frac{1}{3}I_{a}$, the total voltage drop is $3Z_{f}I_{a}$

$$I_{a}= 3I_{a1} = \frac{3E_{a}}{(Z_{o}+Z_{1}+Z_{2})+3Z^{f}}$$

When drawing the system diagram, use [[Per Unit Representation]]

When a [[Generation]] is isolated, we won't connect its zero sequence reactance to the diagram. 

If a resistance is connected to one of the generators and the others are isolated, triple the valu of the resistance 

# Line to Line Fault

$$I_{b}= -I_{c} = \frac{-j\sqrt{3}E_{a}}{(Z_{1}+Z_{2}) + Z^{f}}$$

We see that as zero sequence current is 0, there is no point of connecting neutral to ground

# Double Line to Ground Faults

They can be characterised by a parallel connection of all sequence networks.


