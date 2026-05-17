This is a helpful technique to calculate the stability of the system

This is a [[Frequency Response]] method, especially a graphical procedure for determining the absolute and relative [[Stability]] of closed loop [[Linear System]]

1) Nyquist Path is a closed [[Cauchy's Integral Theorem#Contour|contour]] in the s-plane which encloses the entire RHP of the s-plane, avoiding the [[Singularity]]

CW rotation means +1 to number of encirclements
ACW rotation means -1 to number of encirclements

# Properties

These are derived from [[Residue#Cauchy's Residue Theorem|Cauchy's Residu Theorem]]


- $G$ is a single valued function
- S plane contour avoids the singular points of $G$
- $G$ is analytic except at a finite set of points
- S-G is a conformal mapping

# Construction

![[Pasted image 20250318102605.png]]

# How to use it

For a system to be stable, we investigate the [[Control System#Transfer Function|open loop transfer function]] $1+GH$

It can only be stable if 

$$\text{Net encirclements of (-1,0) = Number of Poles in RHP}$$

For finding the encirclements, find the intersection of C1-contour with the real axis (Setting $\angle{GH} = 180\degree$)

![[Pasted image 20250318105550.png]]

Map these contours and set $s \rightarrow j\omega$

## Smart Way

We only need to plot 4 points

1) $\omega = 0$
2) $\omega = \infty$
3) Imaginary Intercepts
4) Real Intercepts

# Nyquist Stability Criterion

The total number of encirclements of the origin is equal to CW-CCW encirclements

![[Pasted image 20250405010512.png]]

