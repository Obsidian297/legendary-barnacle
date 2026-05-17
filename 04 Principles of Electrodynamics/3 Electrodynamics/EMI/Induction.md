Say that we have two loops, and we pass steady current through one of them.

The second loop will experience [[Magnetostatics#Magnetic Field|B]] 

Using [[Biot Savart Law]], we see that the field is proportional to the current

We can generalize this as 

$$\Phi = M I$$
#caveat 
This only holds true in linear state ie, not saturation.

Using [[Curl#Stokes' Theorem|Stokes']] and [[Ampere's Law#Vector Potential|Mag Potential]]

$\Phi_{Loop 2} = \int B \cdot da_{Loop 2} = \int (\nabla \times A_{Loop 1}) \cdot da_{Loop 2} = \oint A \cdot dl_{Loop 2}$

$\Phi_{Loop 2} = \frac{\mu_{o}I_{Loop 1}}{4 \pi} \oint \oint \frac{dl_{Loop 1}}{r} \cdot dl_{Loop 2}$

$M_{21} = \frac{\mu_{o}}{4 \pi} \oint \oint \frac{dl_{Loop 1}}{r} \cdot dl_{Loop 2}$

As the order of the integrals doesn't matter, we can say that

$$M_{21} = M_{12}$$

We also see that Inductance is a purely geometrical quantity

# Connection with [[EMI|EMF]]

We know that 

$\mathcal{E} = -\frac{d\Phi}{dt} = -M \frac{dI}{dt}$

This tells us that if current flows in one loop, it induces an EMF in the second

The constant  ($L$) is called Inductance 

# Energy in Magnetic Field

$\frac{dW}{dt} = LI \frac{dI}{dt}$
$W = \frac{1}{2} LI^{2}$

There is an alternate way to calculate the energy

$LI = \Phi = \int B \cdot da = \int (\nabla \times A) \cdot da = \oint A \cdot dl$

$W = \frac{1}{2}I\oint A \cdot dl$

Generalising to volume currents using [[Magnetostatics#Continuous Distributions|this]]

$W = \frac{1}{2} \int_{\mathcal{V}}(A \cdot J) d\tau$

Now, using [[Ampere's Law]]

$W = \frac{1}{2 \mu_{o}} \int A \cdot (\nabla \times B) d\tau$

Using [[Del Operator#Product Rules|Product Rules]]

$W = \frac{1}{2\mu_{o}} [(\int_{\mathcal{V}}B^{2}d\tau)- \int \nabla \cdot (A \times B) d\tau]$

$W = \frac{1}{2\mu_{o}} [(\int_{\mathcal{V}}B^{2}d\tau)- \oint_{\mathcal{S}} (A \times B) \cdot da]$

Now, we will integrate over all of space

We get

$$W = \frac{1}{2\mu_{o}} \int_{all \space space} B^{2} d\tau$$

# Why does Magnetic Field need energy to set up
#elab 

As seen from [[Magnetostatics#Lorentz Force|Lorentz Force]], magnetic field does no work.

However, to set up the magnetic field, we need energy

This is because of [[Motional EMF#Faraday's Law|Faraday's Law]]

Setting up the field induces an [[Electrostatics#Electric Field|Electric Field]], which we have to do work against




