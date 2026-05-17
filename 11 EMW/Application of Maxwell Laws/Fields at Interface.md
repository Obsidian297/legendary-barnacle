# Optics

Using [[Maxwell's Laws]], we can see how the [[EMWave]] behave while travelling.

Using a cylinder whose radius is far larger than the thickness, we get the following result:

$$(\tilde{B_{1}} - \tilde{B_{2}})\cdot\hat{n} = 0$$
This tells us that the [[Magnetostatics#Magnetic Field|magnetic field]]'s normal component is same across the interface.

#elab Why are we using a phat cylinder?
This is because the path integral reduces from being an integration to be a simple multiplication


Now, we get a similar result for the [[Electric Displacement]] $$(\tilde{D_{1}}-\tilde{D_{2}})\cdot\hat{n} = \rho_{s}$$

This tells us that if the surface charge is 0, ie, we aren't dealing with [[Conductor]], the electric displacement's normal component is 0

Now we do the same for [[Electrostatics#Electric Field|electric field]]

- Using the [[Induction]] and [[Curl]] relation, we get $$\oint_{C}\tilde{E}\cdot d\hat{t} = \frac{-1}{j} \omega\int\int \tilde{B}\cdot ds$$
- Because there are no surface related phenomenon with the $B$ field, we get the RHS 0

From that, we get the following relation: $(\tilde{E_{1}}-\tilde{E_{2}})\cdot \hat{t} = 0$

Now, we would like to replace the tangent vector with the normal, since the normal is uniquely defined, while there can be infinite tangents.

Hence we get $$(\tilde{E_{1}}-\tilde{E_{2}})\times \hat{n} = 0$$

Finally, using [[Ampere's Law]], we get $$(\tilde{H_{1}}-\tilde{H_{2}})\times \hat{n} = \bar{J_{s}}$$

This is very interesting, this equation is why radar works.

The discontinuity (jump) in the tangential component of the magnetic field across a surface equals the surface current density on that surface
## Boundary Conditions

Inside conductors, we see the following behaviour inside
- $E_{total} = 0$ for both AC, DC
- $H_{total} = 0$ for AC
- $H_{total} \neq0$ for DC
	- This is not the case for superconductors, it is 0

On the surface, we see
- $E_{n}\neq0, E_{t} = 0$
- $H_{t}\neq0, H_{n}=?$
- $B_{t}\neq 0, B_{n}=?$

[[Deriving Circuit Equations]]

