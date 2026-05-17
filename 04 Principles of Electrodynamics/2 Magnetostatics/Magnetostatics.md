# Magnetic Field
In addition to generating an [[Electrostatics#Electric Field|Electric Field]], a moving charge generates a Magnetic Field


# Lorentz Force

$F = q((V \times B) + E)$

As the magnetic force is [[Orthogonality|perpendicular]] to the path, **magnetic forces do no work**

#elab 
It can often seem like the magnetic force does work, however, what happens is that the magnetic force redirects forces, from acting vertically to/from horizontally

# [[Basics of Electrical Engineering#Current|Current]]

Current can be expressed as $\lambda v$, where $\lambda$ is the charge density.

We can rewrite Lorentz force as 

$F = \int I(dl \times B)$

$K$ represents the current per unit width

$J$ represents the current per unit area

Lorentz Force can be rewritten as follows

$F_{mag} = \int(J \times B) d\tau = \int(K \times B) da$

$$\bar{K} = \frac{d\bar{I}}{dl_{\perp}} = \sigma\bar{v}$$

# Continuity Equation

The total current crossing a surface $\mathcal{S}$ is given by

$$I = \int_{\mathcal{S}} J da_{\perp} = \int_{\mathcal{S}} J \cdot da$$

Using [[Divergence#Divergence Theorem|Divergence Theorem]]

$I = \int_{\mathcal{V}} (\nabla \cdot J) d\tau$

Based on the [[Conservation]] of charge, whatever charge comes out must be at the expense of the charge inside.

$\int_{\mathcal{V}} (\nabla \cdot J) d\tau = -\frac{d}{dt} \int_{\mathcal{V}} \rho d\tau = -\int_{\mathcal{V}} \frac{\partial \rho}{\partial t} d\tau$

As the integrands have to be the same

$$\nabla \cdot J = - \frac{\partial \rho}{\partial t}$$
In magnetostatics, $\nabla \cdot J = 0$

# Continuous Distributions in Magnetostatics

Similar to [[Electrostatics#Continuous Distributions|Continuous Distributions in Electrostatics]], 

![[Pasted image 20240607103942.png]]

