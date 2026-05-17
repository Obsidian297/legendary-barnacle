When analysing [[Power System]], we inherently assume that the system is operating in balanced conditions.

However, when a fault occurs in the [[Power Lines]], and one of the following faults occur 

- one line becomes [[Ground]]ed (L-G)
- two lines become shorted and then grounded (2L-G)
- all three lines short circuit each other

Around 70% of the total faults in a system are L-G, ie, one line shorts to the ground

This is seen by the sharp increase in the current of the faulty line as compared to the healthy [[Phase]] lines.

We cannot rely on the [[Per Unit Representation]], we have to look at all 3 phases

Using symmetrical components, unbalanced currents (or voltages) are decomposed into 3 sets of balanced and symmetrical currents (or voltage) phasors 

We will be replicating the unbalanced system by using the concept of [[Span]]

- using positive [[Sequence]]: a - b  - c
- Using negative sequence: a - c - b
- Using zero sequence, ie, all three of them are in the same phase

Basically, $$\bar{I}_{a} = {\bar{I}_{a0}} + {\bar{I}_{a1}} + {\bar{I}_{a2}}$$
We can rewrite this set of equations into

$${\bar{I}_{a}} = {\bar{I}_{a0}} + {\bar{I}_{a1}} + {\bar{I}_{a2}}$$
$${\bar{I}_{b}} = {\bar{I}_{a0}} + \alpha^{2}{\bar{I}_{a1}} + \alpha{\bar{I}_{a2}}$$
$${\bar{I}_{c}} = {\bar{I}_{a0}} + \alpha{\bar{I}_{a1}} + \alpha^{2}{\bar{I}_{a2}}$$

Which can be simplified into a [[Matrix]]

$$\begin{pmatrix} \bar{I_{a}}\\\bar{I_{b}}\\\bar{I_{c}}\end{pmatrix}=  \begin{pmatrix}1 & 1 & 1 \\ 1&\alpha^{2}&\alpha\\1&\alpha&\alpha^2  \end{pmatrix} \begin{pmatrix} I_{a0}\\I_{a1}\\I_{a2}\end{pmatrix}$$

Where $\alpha = 1\angle{120\degree}$

After some mathematical jugglery, we get

$$I_{a0} = \frac{1}{3}(I_{a}+I_{b}+I_{c})$$

## Practical application  of Zero Sequence Circuit
#application 

We can say that the current flowing back from the neutral wire is 3 times the neutral current.

We can monitor if a fault occurs in the system by monitoring the neutral current.

However, it will only detect if a fault interacts with the ground.
Whenever there is no [[Ground]], there will be no zero sequence current
# [[Power]] Invariance

The complex power in a 3-phase circuit is 

$$S = 3 \bar{V}_{sym}^{T}\bar{I}_{sym}^{*}$$

This tells us that the total power is the sum of symmetrical components powers


In open fault, the zero sequence current is always 0

# Star Delta Load

![[Pasted image 20250416212400.png]]

- positive sequence [[AC#Reactance|impedance]] and negative sequence impedance are the same
- Zero sequence impedance is much higher than positive or negative sequence impedance

# Power Lines

- Fully symmetrical lines means full transposition
- Since the power lines are passive and stationary, they do not have inherent direction, hence, they have equal +ve and -ve sequence impedance
- However, as the zero sequence path also involves the earth wire, it is much more than the other impedance
# Synchronous [[Generation]]

![[Pasted image 20250416212731.png]]

Since the generator has a sense of direction, it will have different [[Motional EMF]] depending on the direction of rotation. Hence, it has different values of positive, negative and zero sequence impedance.

In the stator and rotor's [[Magnetostatics#Magnetic Field|magnetic field]] are rotating in the same direction, the relative speed is 0, this is called positive sequence.

No EMF is induced in the negative sequence

# [[Transformer]]

![[Pasted image 20250416212810.png]]
![[Pasted image 20250416212824.png]]
In earthed-star, we close the switch in path P-S. If there's a fault there, the zero sequence current will not pass through the transformer's other winding

The advantage of having delta on the primary side is that if there is a fault on the other side, the zero sequence current will only flow through the other side.

Also, if the load becomes unbalanced, the zero sequence current will not come to the 