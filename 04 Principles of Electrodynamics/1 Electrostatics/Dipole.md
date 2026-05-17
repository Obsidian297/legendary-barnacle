
# Multipole Approximation
If we are trying to find the [[Electric Potential]] of a system far away, we use 

$V(r) = \frac{1}{4 \pi \epsilon_{o}} \frac{Q}{R}$

Where $Q$ is the sum of charges present

However, if $Q$ is 0, the potential isn't exactly 0. 


Looking at a dipole system
![[Pasted image 20240603210856.png]]
Using [[Trig Identities#Law of Cosines|Law of Cosines]] and [[Taylor Series]], we obtain the following expression

![[Pasted image 20240603210907.png]]

![[Pasted image 20240603210037.png]]

## Generalization

Looking at a more generalized charge distribution, 

![[Pasted image 20240603211656.png]]

Where we will use the formula 

$V(r) = \frac{1}{4 \pi \epsilon_{o}} \int \frac{1}{\mathcal{r}} \rho(r') d\tau'$

Using similar expansion tech as last time, we end up with

![[Pasted image 20240603212021.png]]

Which resemble the [[Legendre's Polynomials]]

Hence, we can write that the electric potential of any charge distribution really far away is

$V(r) = \frac{1}{4 \pi \epsilon} \space \Sigma_{n=0}^{\infty} \space \frac{1}{r^{n+1}} \int (r')^{n} P_{n}cos(\alpha) \space \rho(r') \space d\tau'$

# Dipole Moment

$p = \int r' \rho(r') d\tau' = \Sigma q_{i}r_{i}$

$V_{dip}(r) = \frac{1}{4 \pi \epsilon_{o}} \frac{1}{r^{2}} \hat{r} \cdot \int r' \rho(r') d\tau' = \frac{1}{4 \pi \epsilon_{o}} \frac{\mathbb{p} \cdot \mathbb{\hat{r}}}{r^{2}}$

For dipoles, $p = qd$, where d is the vector from the negative charge to the positive charge

# Field of Dipole

Using the fact that field is negative [[Divergence]] of potential, the expression of field is

$E = \frac{p}{4 \pi \epsilon_{o} r^3}(2 cos(\theta)\hat{r} + sin(\theta)\hat{\theta})$
