Similar to [[Dielectrics]], we are taking a look at [[Polarization#Macroscopic View|Macroscopic View]] of the material, where small perturbations cancel each other out

$M$  = [[Ampere's Law#Magnetic Dipole|Magnetic Dipole per Unit Volume]]

It is analogous to [[Electric Displacement]]

In fact, the derivation for [[Ampere's Law#Vector Potential|Magnetic Vector Potential]] is very similar, and gives us the result

$A(r) = \frac{\mu_{o}}{4 \pi}\int_{\mathcal{V}}\frac{J_{b}}{r}d\tau' +  \frac{\mu_{o}}{4 \pi}\oint_{\mathcal{S}}\frac{K_{b}}{r}da$

Where $J_{b}=\nabla \times M$ and $K_{b}= M \times \hat{n}$

# Bound Currents

Let's take a thin slab of uniformly magnetized material.

With a similar logic seen in [[Curl#Stokes' Theorem|Stokes']], every interior point has 0 current flowing, since any rightward current will be cancelled by a leftward current of the same magnitude.

This holds true for all points except the boundary, where the internal currents at the boundary will add up. The peculiar part about this is that no charge actually makes the whole journey around the material, they are all bound to the atom.

# Auxiliary Field

We can say that the current density is the sum of the bound and free current density

$J = J_{b}+ J_f$

Applying [[Ampere's Law]]

$\frac{1}{\mu_{o}}(\nabla \times B) = J_{f} + \nabla \times M$

$\nabla \times \left(\frac{1}{\mu_{o}}B - M\right)= J_{f}$

We will call the term in the brackets as the Auxiliary Field $H$

$H = \frac{1}{\mu_{o}}B - M$

Similar to how [[Flux#Gauss Law|Gauss Law]] was rewritten for dielectrics, we can rewrite Ampere's Law for magnetic materials

$\nabla \times H = J_{f}$

Just like how [[Electric Displacement]] wasn't an exact match of the Electric Field, $H$ isn't an exact match of $B$ as 

$\nabla \cdot H \neq 0$

# Boundary Conditions

![[Pasted image 20240607175014.png]]


