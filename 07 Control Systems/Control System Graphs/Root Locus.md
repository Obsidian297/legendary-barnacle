https://lpsa.swarthmore.edu/Root_Locus/RLocusAll.html

This explains the behaviour of the [[Linear System]] as the system's [[Control System#Transfer Function|transfer function]] changes as a variable changes of the root locus

It plots the change of the [[Response#Characteristic Equation for a Differential System|characteristic equation for a differential system]] on the [[Laplace Transform|s-plane]]

# Characteristic Equation

The characteristic equation of a system is the denominator of the transfer function, it will be in the form of 

$$1+\text{denom(transfer function)} = 0$$

Assuming the characteristic function is $1+GH=0$

The two following relations are the basics of how Root Locus is created

- $|GH| = 1$
- $\angle{GH} = \pm180\degree(2k+1)$


# Rules 

1) Root Locus is symmetric about real axis
	1) This is because the transfer function has real coefficients, so all the poles/zeroes will be real or complex conjugates
2) Total Loci = max([[Singularity|Poles]], Zeroes)

#elab 

Think of this like this, the root locus starts at the open loop poles, and terminates at the open loop zeroes, hence, the number of branches would be depending on the start and terminals

This can also be linked to [[Frequency Response#Laplace of a System|the order of the system]]


1) Total Number of Asymptotes = $P-Z$ 
	1) When $P-Z = 1$, the root locus is a circle
2) Angle of Asymptotes = $\theta = \frac{2X+1}{P-Z} 180\degree$, where $X = P-Z-1$
3) Centroid = $\frac{\Sigma p_{i} - \Sigma z_{i}}{p-z}$
4) Break points are the roots of $\frac{dGH}{ds} = 0$
	1) If the point lies between the poles, it's a breakaway point
	2) If the point lies between the zeroes, it's a break in point
5) Departure Angle =  $180\degree - (\phi_{P} - \phi_{Z})$




 
# Constructing a Root Locus

1) Start by finding the open loop pole (ie, $k=0$). Mark them with crosses
2) Then find the open loop zero (ie, $k=\infty$). Mark them with circles

# [[Stability]] and Root Locus

If the locus lies in the positive real axis, that range of values of $k$ is unstable

For the $k$ where the $j\omega$ is crossed, that is marginally stable system

For the range of values where locus lies in negative half of s plane (not accounting for the [[Frequency Response#Transient Analysis|Transient Analysis]]), the system will be stable

# [[Control System#Transfer Function|Transfer Function]]

$$k = \frac{\Pi_{j=1}^n|s+p_{j}|}{\Pi_{i=1}^{m}|s+q_{i}|}$$

This gives the open loop transfer function at any s

If I want to find when the damping ratio is less than 0.5, make a line whose angle is $cos^{-1}0.5$ and then find the intersection

# [[Frequency Response#Laplace of a System|Analysing a System's Damping]]

In the complex plane, $\zeta$ is a pair of complex conjugate poles, which can be expressed in terms of angle $\phi$, measured from the negative real axis
$$\zeta = cos\phi$$

These are constant $\zeta$ curves, which are lines, which determines the angular location of the poles

The constant $\omega_{n}$ curves are circles, which determines the distance of the pole.


