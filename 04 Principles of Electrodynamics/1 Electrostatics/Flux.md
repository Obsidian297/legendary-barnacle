$$\Phi _{E}= \int_{\mathcal{S}} E \cdot da$$


[[Vector Integral#Surface Integral|Surface Integrals]] refer to flux

Based on [[Electrostatics#Field Representation|Field Representation]], the flux through a given surface is proportional to the number of field lines.

# Gauss Law

$$\oint E \cdot da = \frac{Q_{enc}}{\epsilon_{o}}$$

#elab 

This is derived from the following

![[Pasted image 20240520150920.png]]

Using [[Divergence#Divergence Theorem|Divergence Theorem]]

$\oint _{\mathcal{S}} E \cdot da = \int _{\mathcal{V}}(\nabla \cdot E) d \tau$

Using [[Electrostatics#Continuous Distributions|Substitutions using Distributions]]

$Q_{enc} = \int_{\mathcal{V}} \rho d\tau$

$\int_{\mathcal{V}} (\nabla \cdot E) d\tau = \frac{1}{\epsilon_{o}}\int_{\mathcal{V}} \rho d\tau$

Integrands must be equal, hence we obtain the first of [[Maxwell's Laws]]

$$\nabla \cdot E = \frac{1}{\epsilon_{o}} \rho$$

This could also be obtained from using the [[Divergence]] on the [[Electrostatics#Electric Field|Electric Field]]

#elab 
Regarding the direction of the electric field, while using Gauss' Law, we know the direction apriori

## Symmetry

Gauss Law is best applicable in cases of symmetry, in which cases, we use the following 

1) Spherical Symmetry
2) Cylindrical Symmetry
3) Planar Symmetry

#elab 
The reason why use these cases of symmetries is because the [[Vector Integral#Volume Integral|Volume Integrals]] become very easy to calculate. Otherwise, it becomes next to impossible to integrate.

# Gauss Law Equivalence

#equivalence 
![[Pasted image 20240522172804.png]]



