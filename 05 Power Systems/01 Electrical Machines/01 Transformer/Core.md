$\mu = \frac{B}{H}$
Where 
1) $B$ is the [[Magnetostatics#Magnetic Field|magnetic flux density]]
2) $H$ is the [[Magnetization#Auxiliary Field|magnetic field intensity]]

# DC Magnetization

![[Pasted image 20240816091309.png]]

We see that when we change the excitation voltage of a system, the magnetic field intensity seems to taper off.

This is called DC magnetization saturation.

#elab 
The saturation is caused by the concepts seen in [[Ferromagnetism]]

From [[Ampere's Law]], the current causes magnetic field to be generated, causing the domains in the material to be aligned. After a while, all the domains have been aligned, hence, causing the saturation seen.

## Air Core

Air core is a [[Linear System]]

![[Pasted image 20241026185443.png]]

Adding an air gap causes an increase in current.

This is explained by [[Magnetic Circuit]]

$\Phi \mathcal{R}=\mathcal{F} = ni$

Reluctance increases, which means that for the same amount of flux, the mmf increases. As the number of turns is fixed the current needs to increase.

#caveat 
Adding an air gap increases the reluctance, which pushes the saturation point further. This means that the inductor can be pushed more, which means that higher magnetic field strength can be achieved.


# Dependence of Magnetic Field Intensity

$B$ is linked to the input , as seen from [[Motional EMF#Faraday's Law|Faraday's Law]]

#caveat 
However, $H$ is not

This might be confusing, as $H = \frac{Ni}{L}$, and $i = \frac{V}{R}$ as seen from [[Ohm's Law]]

However, that only holds tru for [[Linear System]]

A magnetic core isn't a linear system, there is [[Induction]] present there

# AC Magnetization


The nature of the system is [[Linear System#Dynamic System|dynamic, has memory]]

![[Pasted image 20240607180135.png]]


$B_{r}$ is the residual flux density $(c,f)$.

$H_{c}$ is the magnetic field intensity needed to make the flux density 0 $(d,g)$

As seen from above, $B(t)$ will be in the form of $V(t)$ as $\Phi_{B}$ is sinusoidal, which means that the voltage in the secondary windings will also be sinusoidal. 

However, $H$ is not

#elab 
This is why we feed a voltage source into the [[Transformer]], since if we fed a sinusoidal current source, $H$ will be sinusoidal, which means that $B$ will not be sinusoidal, which means that $\Phi_{B}$ is not sinusoidal, which means the voltage in the secondary windings will also not be sinusoidal

We see that the iron core is non-linear, as seen from the presence of the following behavior

1) Saturation
2) Hysteresis

The area of the hysteresis curve shows the energy losses of the system.

For systems with high frequency, this loop is completed many times, leading to high energy losses.

$$Hystersis\space Loss \space  \propto \space (Area \space Under \space B-H \space curve) \times (frequency)$$


## Why does the hysteresis not follow the same line?

This is because these [[System]] stores some energy, which means that  when the magnetic field is reversed, more energy is needed to reverse it.

## How to make the graph?

If we draw the graph of $B, t$, we see that the chosen value of $B$ depends on not just the value of $H$, but also on the past of $H$, ie, if the magnetic field intensity was increasing in the past

Here, $B(t) = f(H, \frac{dH}{dt})$

## Why is frequency 50-60Hz?

#practical 

- Higher frequencies mean more hysteresis loss + [[Power Transmission#Skin Effect|skin effect losses]]
- Lower frequencies mean exponentially larger [[Transformer]] size
# Why do we [[Ground]] the core?

Specifically, we ground the secondary side in a [[Basics of Machines#Basics of Solving Circuits Star Delta Transformation Star Delta Connection|star connection]] 
 

# Harmonic Analysis 

In a no load situation, when we are measuring the current drawn in primary winding, we see that the current is a periodic function, a sum of functions with harmonic frequencies, like in [[Fourier Analysis]]
## No Load Vs Load

$N_{1}i_{1,0} = F_{core}$


$N_{1}i_{1} = F_{core} + N_{2}i_{2}$

The reason why the $N_{1}i_{1}$ is sinusoidal despite $F_{core}$ not being sinusoidal is because $F_{core}$'s contribution is very small compared to $N_{2}i_{2}$.

This is more pronounced when the load across the secondary windings increases 

$F_{core}$ is responsible for [[Magnetization]] of the core

If we are comparing currents in load vs no load, we have to consider the primary windings, since

1) In no load condition, there is no current through the secondary winding
2) Both windings have different number of turns, ie, different number of turns

$THD=\frac{\sqrt{\Sigma_{k=2}^{n}I_{k}^{2}}}{I_{1}}$

# Determining RMS value of induced EMF

$$E = \frac{1}{\sqrt{2}}N_{1}\phi_{m}2 \pi f = 4.44 N_{1}f \phi_{m}$$





