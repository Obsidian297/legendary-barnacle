Let's look at [[Ampere's Law]] applied for [[Magnetization#Auxiliary Field|Auxiliary Field]]

$\oint H \cdot dl = I_{net}$

In simple terms, if the mean length is $l$ and the number of turns is $N$, we get

$Hl = Ni$

We know that $B = \mu H$

$B = \mu \frac{Ni}{l}$

Magnetic flux is given by

$\Phi = BA = \mu \frac{NAi}{l}$

# Magnetic Equivalence to [[Ohm's Law]]

Just like there is an electromotive force, there is a magnetomotive force, $\mathcal{F}$.

$\mathcal{F}= Ni$

$\mathcal{F} = \Phi \mathcal{R}$

Where
- $\mathcal{R}$ is the reluctance of the circuit, ie, how hard it is for the circuit to magnetized. It is the magnetic equivalent to resistance.

Using the above equation, we get

$\mathcal{R} = \frac{l}{\mu A}$

# Effectiveness of the Model

There are some issues with this model, those being

1) A small amount of the flux associated with the circuit is leaked into the air, around 5%
2) Calculation of $l$ and $A$ require many assumptions, which may not always hold true, like how $\Phi = \int B \cdot dA$ has been automatically put as $BA$
3) In materials exhibiting [[Ferromagnetism]], $\mu$ changes with the amount of flux linked, which causes changes in $\mathcal{R}$
4) If there is an air gap in the core, the effective area increases

# When to use which type of circuit?
#elab 

Electrical Circuit should be used
1) When we want to understand the [[power]] supply requirement
2) When we want to understand the terminal characteristics 

Magnetic Circuits should be used
1) When we want to design the machine
2) When we want to understand the internal characteristics


