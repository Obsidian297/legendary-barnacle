# Curl of Electric Field

Let's find the [[Curl]] of [[Electrostatics#Electric Field|Electric Field]]

$\nabla \times E = 0$

as

$\oint E \cdot dl = 0$

Which means using the points in [[Helmholtz Theorem#Irrotational Field|the given equivalence]] and [[Curl#Stokes' Theorem|Stokes Theorem]], we obtain the curl of the electric field to be 0

## Path Independence
#elab 

The condition that $\nabla \times E = 0$ implies the following

$\frac{\partial E_x}{\partial y} = \frac{\partial E_y}{\partial x}$

This is the condition for [[Exact Differential]]

![[Pasted image 20240520162356.png]]


# Electric Potential

Using [[Helmholtz Theorem]], we see that the Electric Field is a unique field that can be written as  [[Gradient]] of a scalar field.

$$E = - \nabla V$$
# Potential at Infinity
While taking potential, we take a reference point $\mathcal{O}$

Generally speaking, we take the reference point as infinity, as seen from [[Helmholtz Theorem]]

When talking about taking other potential references, we want to take the reference potential to be 0

# [[Principle of Superposition]]

Just like [[Electrostatics#Electric Field|Electric Field]], potential obeys superposition.

This is because potential is obtained from integration, which is a linear function.

# Potential Energy

To find out the amount of work per unit chare needed to move a charge from point $a$ to $b$, we use the concept of potential energy

$\frac{W}{Q} = V(b) - V(a)$

Where $V$ is [[Electric Potential]]

For a system of discrete charges, we can use

$W = \frac{1}{2} \Sigma_{i=1}^{n}\space q_{i}V(r_{i})$

#caveat 
The half is there to adjust as we are counting every pair twice

For continuous charges, we use

$$W = \frac{\epsilon_{o}}{2} \int E^{2} d\tau$$

Derived from integral of $\frac{\epsilon}{2} \int V (\nabla \cdot E) d\tau$ (obtained from [[Flux#Gauss Law Equivalence|Gauss Law Equivalence]]) and then using [[Vector Integral#Integral Calculus Integration By Parts|IBP for Vector Integrals]]

Where we are integrating over all of space

#caveat 
There is a difference between the two expressions, $W = \frac{\epsilon_{o}}{2} \int E^{2} d\tau$ takes into account the energy of creating the charges.

However, as seen from [[Energy of Point Charge]], this is not a trivial matter

It is important to know that [[Principle of Superposition]] fails with potential energy as it is no longer a linear term.

# Interaction Energy





