# [[Curl]] of [[Magnetostatics#Magnetic Field|B]]

Let's find the integral of $B$ around a circular path of radius $s$

$$\oint B \cdot dl = \oint \frac{\mu_{o}I}{2 \pi s} dl = \mu_{o}I_{enc}$$

We also know that $I_{enc} = \int J \cdot da$

Now applying [[Curl#Stokes' Theorem|Stokes']], we get 

$$\nabla \times B = \mu_{o}J$$

However, this isn't the rigorous proof

Taking a look at [[Biot Savart Law]]

$$B(r) = \frac{\mu_{o}}{4 \pi} \int \frac{J(r') \times \hat{r}}{r^{2}} d\tau'$$

#caveat 
Here, we will see the difference between primed and unprimed coordinates. 

Primed coordinates are associated with the quantities associated with generating the source.

When we will take the curl/divergence, we will take it wrt the unprimed coordinates

Now applying [[Divergence]]

$\nabla \cdot B(r) = \frac{\mu_{o}}{4 \pi} \int (\nabla \cdot \frac{J \times \hat{r}}{r^{2}}) d\tau$

And then applying [[Del Operator#Product Rules|Product Rules]]

Now, let's look at the split terms

$\frac{\hat{r}}{r^{2}}\cdot (\nabla \times J) =0$

As the curl is taken wrt the [[Del Operator#Primed vs Non-Primed|unprimed coordinates]], it is equal to 0

As for $\nabla \times \frac{\hat{r}}{r^{2}}$, this is 0

Hence, $$\nabla \cdot B = 0$$

The divergence of $B$ is 0

Now, taking the curl, we get

$$\nabla \times B = \mu_{o}J$$

# Magnetic Monopoles
#elab 

As seen from above results, $\nabla \cdot B = 0$

This tells us that $B$ doesn't have any sinks or sources.

Importantly, this tells us that magnetic monopoles cannot exist.

# Vector Potential

From [[Helmholtz Theorem]], we can say that $B$ is a solenoidal field.

Hence, we can express it as follows the curl of a vector potential $A$

$B = \nabla \times A$

Now, we can modify Ampere's Law

$\nabla^{2}A = -\mu_{o}J$

This is the [[Laplace's Equation|Poisson's Equation]] for magnetism.

Unfortunately, $A$ is not as useful as [[Electric Potential]], as $A$ is a vector field and as seen from [[Magnetostatics]], magnetic fields do no work

# Ampere Law Equivalence
#equivalence 

![[Pasted image 20240607141717.png]]

# Magnetic Dipole

Similar to [[Dipole#Multipole Approximation|Multipole Approximation seen in electric dipoles]]

$\frac{1}{r} = \frac{1}{\sqrt{r^{2}+ (r')^{2} - 2rr'cos(\alpha)}} = \frac{1}{r} \Sigma_{n=0}^{\infty} \space (\frac{r'}{r})^{n} P_{n}cos(\alpha)$

Where $\alpha$ is the angle between $r$ and $r'$ and $P_{n}$ are [[Legendre's Polynomials]]

Hence, we can write $A(r)$ as 

$A(r) = \frac{\mu_{o}I}{4 \pi} \oint \frac{1}{r}dl = \frac{\mu_{o}I}{4 \pi}\Sigma_{n=0}^{\infty} \space \frac{1}{r^{n+1}} \oint ({r'})^{n} P_{n}cos(\alpha) dl'$

Since the first term represents monopole, it will be disregarded here

Hence, assuming dipole behaviour to dominate, we get

$A_{dip}(r) = \frac{\mu_{o}}{4 \pi} \frac{m \times \hat{r}}{r^2}$

Where 

$m = I \int da$






