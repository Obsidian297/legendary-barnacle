#mechanics 

Here, we are looking at the energy and force in [[Dielectrics]]

# Energy In Dielectric Systems

If the space between the [[Capacitance|Capacitor]] is filled with a dielectric of constant $\epsilon$

$C = \epsilon C_{vac}$

As seen from [[Electric Potential]], the energy of any system can be given by 

$W = \frac{\epsilon_{0}}{2} \int E^{2}d\tau$

In a dielectric, this will be changed to

$W = \frac{1}{2} \int \epsilon_{r}E^{2}d\tau = \frac{1}{2} \int D \cdot E d\tau$

#caveat 
It is important to note that both of the above equations represent 2 different concepts

$W = \frac{\epsilon_{0}}{2} \int E^{2}d\tau$ refers to moving each of the free and bound charges into the final place. This doesn't involve the squeezing and twisting of [[Dipole]] as seen during [[Polarization]]

$W= \frac{1}{2} \int D \cdot E d\tau$ refers to the energy taken to place the free charges and letting the dielectric react accordingly. 

**The spring energy is included in the second one**

As seen from [[Polarization#Macroscopic View|taking a macroscopic view]], even if the spring energy is electrical in nature, it won't be included in the first formula since we are taking a look at the macroscopic perturbations.

To find out the spring energy, we just have to subtract these two energies.

# Fringing Fields

At the edges of the plates of a capacitor, there exists a fringing field or edge field

The field cannot terminate at the edges of the plates, as otherwise, the [[Vector Integral#Line Integral|Line Integral]] around the closed loop wouldn't be 0.

![[Pasted image 20240607091441.png]]

Calculating the fringing fields is fr fr hard cuh no cap

Hence, we will find the energy of the system

![[Pasted image 20240607092704.png]]

If we are pushing the [[Dielectrics]] very slowly, like fr no cap like erm... what the si(om)g(o)ma 

Then the force is given by

$W = \frac{1}{2} CV^2$

Where $C = \frac{\epsilon_{o}w}{d}(\epsilon_{r}l - \chi_{e}x)$


$F = -\frac{dW}{dx}$

The minus sign is there to indicate that it is equal to the force exerted by the fringing fields so that there is no acceleration

Hence, $F = - \frac{\epsilon_{o}w\chi_{e}}{2d}V^2$ 




