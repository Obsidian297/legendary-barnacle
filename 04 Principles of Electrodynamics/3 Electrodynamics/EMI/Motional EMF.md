Generators generate motional [[EMI|EMF]] 

Pulling a wire frame in a [[Magnetostatics#Magnetic Field|Magnetic Field]], and using the [[Right Hand Rule]], the free charges get pushed to the edges. That separation causes an [[Electrostatics#Electric Field|Electric Field]], thus an EMF is generated

$$\mathcal{E} = \oint f_{mag} \cdot dl = vBl$$

#caveat 
Magnetic fields aren't doing work, they are redirecting the force needed to the pull the wire frame, which becomes the EMF

Net energy will be conserved, since the $f_{pull}$ contributes nothing to the emf, and $f_{mag}$ contributes nothing to the physical work
# Faraday's Law

This can be expressed in a different way.

Let's define $\Phi_B$ as the magnetic flux cut by the wire frame.

For a rectangular frame,

$\Phi_{B} = Blx$

$$\frac{d \Phi_{B}}{dt} = -Bh \frac{dx}{dt} = -Blv$$

This is equal to the motional emf

$$\mathcal{E} = -\frac{d\Phi_{B}}{dt}$$

Using definition of [[Electric Potential]]

$\mathcal{E} = \oint E \cdot dl = -\frac{d\Phi_B}{dt}$

$\oint E \cdot dl = - \int \frac{dB}{dt} da$

Using [[Curl#Stokes' Theorem|Stokes']], this leads to Faraday's Law

$$\nabla \times E = -\frac{\partial B}{\partial t}$$

In other words, changing magnetic fields induce an electric field

# Flux Paradox

#Sources 
https://en.wikipedia.org/wiki/Faraday_paradox

# Eddy's Current 
#Sources 
https://en.wikipedia.org/wiki/Eddy_current




# Lenz Law

To maintain conservation of energy, the induced electric fields will oppose the change in flux

Use [[Right Hand Rule]] to determine direction of current

# Fleming's Law

Left hand is used for motors
Right hand is used in generator

![[Pasted image 20241018092414.png]]

![[Pasted image 20241018092508.png]]









