Junctions are formed when two [[Electronic Device]]s of different [[Doping]] or electrical natures are in physical contact.

After joining, the material properties remain the same (vacuum level, conduction and valence band).

Let's look at a p-n junction and its [[Energy Gap]]

![[Pasted image 20240904145702.png]]
This is the energy diagram of a [[Diode]]

The procedure to make such a diagram is
#elab 
1) The fermi level will be constant throughout the semiconductor (this holds true when no voltage has been applied)
2) Shift the energy gaps, and make thick lines for the $E_{c}, E_{v}$ 
# Depletion Layer
![[Pasted image 20240909144038.png]]
![[Pasted image 20240909143829.png]]

Using [[Laplace's Equation|Poisson's Equation]], we fine

$\frac{dE}{dx} = \frac{\rho}{\epsilon}$

In a semiconductor, charge density is $\frac{-qN_{A}}{\epsilon}$ in the left side, and $\frac{qN_{D}}{\epsilon}$ in the right side.

Integrating and setting bound as 0 at $x = -x_{p}$ and at $x = x_{n}$

As [[Electrostatics#Electric Field|Electric Field]] is [[Continuity|continuous]], we get the following relation 

$\frac{-qN_{A} x_{p}}{\epsilon} = \frac{-qN_{D}x_{n}}{\epsilon}$

$N_{A}x_{p} = N_{D}x_{n}$

Integrating once again for [[Electric Potential]]

$V(x) = \frac{qN_{A}}{\epsilon} \left(\frac{x^{2}}{2} + x \cdot x_{p}\right)+ \frac{qN_{A}}{\epsilon} \frac{x_{p}^{2}}{2}$ for $-x_{p} < x < 0$

As voltage is also continuous, at $x= -x_{p}$, $V(x) =0$

$V(x) = -\frac{qN_{D}}{\epsilon} \left(-\frac{x^{2}}{2} + x \cdot x_{n}\right)+ \frac{qN_{A}}{\epsilon} \frac{x_{p}^{2}}{2}$ for $0 < x< x_{n}$

At $x=x_{n}, V(x) = V_{bi}$

$V_{bi} = \frac{q}{2 \epsilon} (N_{D}x_{n}^{2} + N_{A}x_{p}^{2})$

Using above relationship

$V_{bi} = \frac{q}{2 \epsilon}x_{n}^{2} \space\frac{N_{D}}{N_{A}}(N_{A}+N_{D})$

$$
V_{bi} = V_{T}ln(\frac{N_{A}N_{D}}{n_{i}^{2}})
$$

## Approximations used

1) At $x=0$, we assume that the free charge carriers are 0  in the depletion region
2) There is no electric field to the extreme left and right (usually called quasi-neutral regions). This is to neglect the effects of [[Currents in Semiconductor#Diffusion|Diffusion]]

The reason why we say that in neutral conditions, the amount of charge must be the same. This is because [[Flux]] lines must begin and end on charges of opposite sign. Therefore, if the charge wasn't equal, the field wouldn't be contained in the depletion width, but would extend further until the enclosed charges become equal.
# Tunnel Diode

This is a heavily doped junction (called abrupt junction). This is a consequence of [[Schrodinger's Wave Equation#Tunneling|tunnelling]]

![[Pasted image 20240904150146.png]]

# Schottky Junction

If we keep metal and semiconductor, the metal has a lower [[Charge Carriers#Fermi-Dirac distribution function|Fermi Level]] than the semiconductor, meaning that that the electrons will diffuse into the metal.

![[Pasted image 20240904143605.png]]
$V_{bi} = \frac{kT}{q} ln(\frac{N_{D}N_{A}}{n_{i}^{2}})$ 

# Bipolar Junction
![[Pasted image 20240904150342.png|700]]
# Metal Oxide Diode

![[Pasted image 20240904151059.png|1000]]

Oxides have a large energy band gap

Direction shows which side is positive/negative. If it goes from SE to NW, SE is positively charged.

#elab 
The line showing the field (drawn on top of the insulator) is derived from [[Laplace's Equation]] as the potential in a region with no charge density is linear.

Unlike other junctions, we don't see bending of the energy band diagrams since the Metal

# Vacuum Level

To understand the flow of electrons, look at the difference between Fermi Levels (Conduction band for the insulator) 

# P-Intrinsic-N

This has the same logic as the linear curve that is there in insulators.

![[Pasted image 20241126223418.png]]