Using this page, one can understand all the characteristics of [[Electronic Device]]

Once we have the [[Energy Gap]] bending , this gives us voltage 

If we have the voltage, we can get the [[Electrostatics#Electric Field|electric field]]

Using the [[Laplace's Equation]], we can find the charge density

Using the equations learnt in [[Currents in Semiconductor]], we can figure out the carrier concentration. 

$E_{c}(x) = -qV(x) \rightarrow \mathscr{E}(x) =\frac{-dV(x)}{dx} {\rightarrow} \frac{\partial \mathscr{E}(x)}{\partial x} = \frac{\rho}{\epsilon} \rightarrow \rho(x) = q(charge \space concentration)$
# Total Current

$I_{total} = I_{drift} + I_{diffusion} = I_{o}(e^{\frac{V_{A}}{V_{T}}} -1)$

$I_{o}$ is drift

In cases of [[Voltage Application]] of PN [[Junction]], we see

1) For $V_{A}>0$, diffusion reigns supreme
2) For $V_{A}<0$, drift overpowers


# Current across the Junction

We know that $I_{total} = I_{electron} + I_{hole}$

When voltage is applied across a junction, the hole and electron currents change as follows

![[Pasted image 20241014143014.png]]

See how the total current remains constant.

Now, if we look at the electron flow, since the wires only conduct electrons, at the first point of the semiconductor, 2 electrons and 2 holes are magically appearing

This is telling us that there is a generation event happening at the P side

# Current Continuity

At steady state

$J_{in} = J_{out}$

Now, we will apply [[Flux#Gauss Law|Gauss Law]]

$\frac{J_{in}-J_{out}}{\partial x} = \frac{-q \Delta n}{\tau}$

Where $\tau$ is the recombination time


$$\frac{-1}{q} \frac{\partial^{2}\Delta n}{\partial x^{2}} = \frac{\Delta n}{D_{n} \tau} + G -R$$

