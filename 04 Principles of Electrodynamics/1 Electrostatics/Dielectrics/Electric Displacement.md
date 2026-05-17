Inside [[Dielectrics]], we can say that the total charge density is

$\rho = \rho_{b} + \rho_{f}$

These free charges can be due free electrons in the dielectric or ions present in the dielectric.

Now using [[Flux#Gauss Law|Gauss Law]] and results from [[Polarization]]

$\epsilon_{o} \nabla \cdot E = \rho = \rho_{b} + \rho_{f}  = - \nabla \cdot P + \rho_{f}$

$\nabla \cdot (\epsilon_{o} E + P) = \rho_{f}$

The term in the parenthesis, it is called **Electric Displacement**

$D = \epsilon_{o} E + P$

Now, the expression for charge density in dielectrics, using electric displacement in the form of Gauss Law becomes

$$\nabla \cdot D = \rho_{f}$$
# What happened to $\sigma_{b}$
#elab 

Gauss Law can't be applied at the surface of the dielectric as $\rho_{b}$ blows up.

This makes sense as the [[Polarization]] outside the material is abruptly 0, giving us a [[Dirac Delta Function]]

To handle this inconsistency, we take $\sigma_{b}$ as its own separate thing and while making a Gaussian surface, we take the boundary of the surface to be just inside the surface.
# Difference between Electric Displacement and [[Electrostatics#Electric Field|Electric Field]]
#caveat 

While their Gauss Laws seem similar, there is a massive difference between the two terms.

$D(r) \neq \frac{1}{4 \pi \epsilon} \int \frac{\hat{r}}{r^{2}} p_{f} \space d\tau$

This is because unlike the electric field, there is no requirement for the [[Curl]] of $D$ to be 0.

Hence, there is no equivalent to [[Electric Potential]], since the [[Helmholtz Theorem]] can't have a field with non-zero curl be represented as the [[Gradient]] of a field.

While solving, if [[Flux#Symmetry|Symmetry]] is involved, the curl becomes 0.

If question can't be solved using symmetry, then we have to assume that $D$ isn't determined by $\rho_f$

# Boundary Conditions

For problems involving dielectrics, we invoke the following boundary conditions

$D^{\perp}_{above} - D^{\perp}_{below} = \sigma_{f}$

$D^{\parallel}_{above} - D^{\parallel}_{below} = P^{\parallel}_{above} - P^{\parallel}_{below}$


