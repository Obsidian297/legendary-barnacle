There are two types of currents in [[Electronic Device]]
1) Drift (caused by [[Electrostatics#Electric Field|Electric Field]])
2) Diffusion (caused by concentration gradient)

# Drift
There is no directionality in the movement of electrons, as seen in [[Ohm's Law]]

As $v=0 \rightarrow no \space E \rightarrow 0 \space current$

The electron keeps moving and colliding, leading to two types of scattering

1) Phonon
2) Ionised impurity scattering

$\tau =$ mean time between two scattering events
$l =$ mean scattering distance

Now, let's apply voltage. This causes an acceleration to form

#caveat 
Remember to use effective mass, as derived from [[Schrodinger's Wave Equation]]

$v = \frac{q \tau}{m^{*}} E$

$\mu = \frac{q \tau}{m^{*}}$

$v = \mu E$

$\mu$ is dependent on both phonon and ionised impurity scattering

## Drift Current

$J =$ [[Flux]] $\times q$

$J = (no \space of \space e) \times \mu \times E \times q$

From Ohm's, we know

$J = \sigma E$

Mobility is different for different [[Charge Carriers]]

$$J_{Total} = J_{e}+ J_{h} = q (n \mu_{e} + p \mu_{h})E$$

#elab 
While the direction of the flow of the electrons is opposite to the flow of holes, their currents will add up because of [[Basics of Electrical Engineering#Current|convention]]

## Saturation Velocity

![[Pasted image 20240911111359.png|600]]


## Comparison of Mobility

Holes are much much more mobile than electrons. When talking about velocity saturation, hole current can be neglected.

# Diffusion

This is caused by the concentration gradient of [[Charge Carriers]]

$$\Phi = \frac{l}{\tau}\left(\frac{n_{l}}{2} - \frac{n_{r}}{2}\right)= \frac{1}{2} \frac{l}{\tau} \frac{n_{l}-n_{r}}{\Delta x} l = -\frac{1}{2} \frac{l^{2}}{\tau}\frac{\partial n}{\partial x}$$

$$J = q D_{n}\frac{\partial n}{\partial x}$$

Calculating for both charge carriers, we get total diffusion current

It is the recombination of the quasi-neutral region

# Einstein Relationship

This is derived by equating both drift and diffusion currents

$\frac{D_{n}}{\mu} = \frac{kT}{q}$

