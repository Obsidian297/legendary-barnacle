
| Law                                                                              | Name                                                  |
| -------------------------------------------------------------------------------- | ----------------------------------------------------- |
| $\nabla \cdot E = \frac{1}{\epsilon} \rho$                                       | [[Flux#Gauss Law\|Gauss Law]]                         |
| $\nabla \cdot B = 0$                                                             | [[Ampere's Law\|Non Existence of Magnetic Monopoles]] |
| $\nabla \times  E = -\frac{\partial B}{\partial t}$                              | [[Motional EMF#Faraday's Law\|Faraday's Law]]         |
| $\nabla \times B = \mu_{o}J + \mu_{o}\epsilon_{o} \frac{\partial E}{\partial t}$ | [[Ampere's Law]] with [[Maxwell's Correction]]        |
# Tragedy of Magnetic Charge

In free space, where $\rho = 0$ and $J = 0$

![[Pasted image 20240613000210.png]]

If we replace $E$ with $B$ and $B$ with $- \mu_{o} \epsilon_{o}E$, to maintain the symmetry, we need the existence of magnetic charge, cos [[Flux#Gauss Law|Gauss Law]] fails

If magnetic charge existed, then we get

![[Pasted image 20240613000612.png]]

# Are Maxwell's Equations Overdetermined?

The [[Divergence]] equations are boundary conditions, only a set of [[Vector]] that satisfy the [[Curl]] equations will also satisfy the divergence equations.

The divergence equations are 1st order [[Partial Derivative]] equations, they are coupled, as the time dependence of one field affects the other field

If I look at [[Del Operator#Product Rules|product rules]], and take the curl of the curl equations, I get

$$\nabla^{2}E = \mu_{o}\epsilon_{o}\frac{\partial^{2}E}{\partial t^{2}}$$ $$\nabla^{2}B = \mu_{o}\epsilon_{o}\frac{\partial^{2}B}{\partial t^{2}}$$

These are equations for waves in the form $$\nabla^{2}f = \frac{1}{v^2}\frac{\partial^{2}f}{\partial t^{2}}$$

Which leads us to the discovery of [[EMWave]]

