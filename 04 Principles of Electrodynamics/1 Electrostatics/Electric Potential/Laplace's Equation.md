In [[Electrostatics]], our main task is to find out the electric field. This is a much more difficult task then it seems, since the cases that we are used to dealing with, have been using symmetry or aspects of [[Flux#Gauss Law|Gauss Law]].

Hence, it is easier to deal with [[Electric Potential]].

However, it is also often too difficult, especially in cases with [[Conductor]] where $\rho$ is free to move around.

Hence, we will use Poisson's Equation

$$\nabla ^{2}V = -\frac{\rho}{\epsilon_{o}}$$

Where $\nabla ^{2}$ is [[Laplacian]]

In fact, we will be dealing with a simplification of Poisson's, which is called Laplace


$$\nabla ^{2}V = 0$$

# Understanding Laplace's Equation

1) In one dimensions, Laplace's Equation is an averaging function, ie, for any $a$, $V(x)$ is given by 
   
   $V(x) = \frac{1}{2}[V(x+a) + V(x-a)]$
		#elab 
		This can be understood by looking at what the [[Laplacian]] does. It measures the curvature of the scalar quantity
	For higher dimensions, Laplace's Equation is an averaging function for all points around the given point, ie, 
	
	$V(x,y) = \frac{1}{2 \pi R} \oint V  dl$
	
	OR
	
	$V(x,y,z) = \frac{1}{4 \pi R^{2}}\oint V da$
	
	
2) Laplace's Equation tolerates no local maxima or minima, as it would violate point 1. Any maxima/minima must occur at the end points/boundary
   
   [[Saddle Point]] can exist

## Averaging and [[Principle of Superposition]]
#elab 

Using [[Spherical Coordinates]], we see that the average [[Electric Potential]] over a spherical surface produced by a system of charges located outside the surface is the same as the potential produced by that system at the center of the spherical surface.

It is important to note that although the math is more rigorous for other shapes, this holds tru for all shapes

The importance of a result like this is that this allows us to essentially ignore whatever the system is like inside the sphere and heavily simplify the situation. 

## Method of Relaxation

This is the method used by computers to solve Laplace's. First, boundary conditions are taken, based on which guesses for interior values are taken.

Then, the computer averages the given values repeatedly until the change in the values is negligible.

# Earnshaw's Theorem

This theorem states that a system of charged particles cannot be held in [[Electrostatics|electrostatic]] equilibrium.

For a point in free space to be in equilibrium, small disturbances should push the charge back to equilibrium. This means the electric field points towards the point of equilibrium.

This means that the [[Divergence]] of the electric field must be negative at the point of equilibrium 

However, as seen from [[Flux|Gauss Law]], the divergence of the electric field in free space must be 0, which is cross verified from [[Laplace's Equation|Laplace's Equation]]

# First Uniqueness Theorem

The solution to Laplace's Equation is uniquely determined for some volume $\mathcal{V}$ if the volume is specified for some surface $\mathcal{S}$

In other words,
The potential in a volume $\mathcal{V}$ is uniquely determined if
1)  the charge density throughout the region
2)  the value of $V$ on all boundaries, are specified

# Second Uniqueness Theorem
In a volume $\mathcal{V}$ surrounded by conductors and containing a specified charge density $\rho$, the electric field is uniquely determined if the total charge on each conductor is given 


# Solving Laplace's

| Problem faced                                                        | Applicable Method          | Additional Notes                                                              |
| -------------------------------------------------------------------- | -------------------------- | ----------------------------------------------------------------------------- |
| When [[Electric Potential]] is specified on some boundary or surface | Variable Separation        | Solution is a product of functions, each of which depend on only one variable |
| When it makes sense to use [[Spherical Coordinates]]                 | [[Legendre's Polynomials]] | ![[Pasted image 20240601235931.png]]                                          |
|                                                                      |                            |                                                                               |
|                                                                      |                            |                                                                               |
#Sources 
https://www.physics.usu.edu/Wheeler/EM3600/Notes11SeparationOfVariablesSpherical.pdf
