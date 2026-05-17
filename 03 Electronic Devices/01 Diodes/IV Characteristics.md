When seeing the [[Currents in Semiconductor]] in [[Voltage Application]], we see the following graph

![[Pasted image 20241016140600.png]]

# Types of Current

1) Diffusion Current
   
   Diffusion or low level injection refers to when the number of minority carriers generated is small compared to the majority [[Charge Carriers]].

![[Pasted image 20241126234158.png]]

2) Recombination Current
   
   Here, the recombination current is caused by the holes and electrons combining in the depletion width.
   
3) Generation Current
   
   This is caused by thermal generation in the depletion region
   
4) High Level Injection
   
   Here, the minority carriers approach the level of the majority carrier

![[Pasted image 20241126234232.png]]

5) Ohmic Effects
6) Breakdown



Diffusion current is when recombination occurs in the Quasi Neutral Region.

Recombination current is when recombination occurs in the depletion region.


$I_{o} = qA(\frac{D_{p}}{L_{p}}\frac{n_{i}^{2}}{N_{D}} + \frac{D_{n}}{L_{n}}\frac{n_{i}^{2}}{N_{A}})$

In recombination, current is proportional to $e^{\frac{V_{A}}{2V_{T}}}$

In diffusion, current is proportional to $e^{\frac{V_{A}}{V_{T}}}$

In high level injection, current is proportional to $e^{\frac{V_{A}}{2V_{T}}}$

## Different types of Semiconductors

![[Pasted image 20241119020728.png]]

- $I_{o}\propto{1}/{EG}$
- $n_{i}\propto 1/EG$
- $V_{bi} \propto EG$
- $V_{br}\propto EG$
# Current Continuity 
![[Pasted image 20241023031819.png]]

$$\frac{-1}{q}\frac{\partial^{2}\Delta n}{\partial x^{2}} = \frac{\Delta n}{D_{n}\tau}+G-R$$

# Diode Current Transition

We know that $I = I_{o}e^{\frac{V_{A}}{V_{T}}}$

To see what change in voltage causes a change in current of order of 10, we find that there's a $60mV$ needed.

This is also called subthreshold slope (mV/dec). Recall [[OpAmp with Capacitors#Why $3dB$?|3dB]]


# Breakdown

![[Pasted image 20241023122243.png]]

## Avalanche

This occurs in reverse bias.

The minority [[Charge Carriers]] move through the depletion width, colliding with the lattice. The energy loss is in the form of heat.

Once there is enough reverse bias, the energy loss in each collision is more than the [[Energy Gap]], causing the lattice electrons to leave. Now these electrons will also start to move because of the [[Electrostatics#Electric Field|electric field]]. 

This means that 1 electrons became 2, which became 4 and so on, which is analogous to an avalanche.

The number of collisions is 

$$collisions = \frac{mean \space width}{mean \space free \space path} = \frac{V_{barrier}}{Energy \space per \space drop}$$

Each collision drops the energy a certain amount. Collisions drop the energy till it reaches the other side of the junction, at which point there is no extra energy in the charge carrier.

Collisions will stop to occur once the minority carrier reaches the other side. The mean free path is defined as the distance between two atoms. 

This is how the energy POV and the physical POV are one and the same

## Zener Breakdown

Zener is important in diodes which are heavily doped on both sides of the junction due to narrow width.

This is caused by [[Schrodinger's Wave Equation#Tunneling|tunnelling]], as seen in [[Junction#Tunnel Diode|tunnel diodes]]

## Avalanche vs Zener

$V_{br} < \frac{4E_{G}}{q} \Longrightarrow$ Zener

$\frac{4E_{G}}{q} < V_{BR} < \frac{6E_{G}}{q} \Longrightarrow$ Both avalanche and Zener

$V_{BR} > \frac{6E_{G}}{q} \longrightarrow$ Avalanche


## Differentiating between Zener and Avalanche Diode

Let's look at how temperature affects their mechanisms: bandgap and tunnelling.

Zener diodes, more tunnelling happens with more temperature as the voltage required to tunnel becomes less with more temperature

Avalanche diodes, smaller range of valu show breakdown with more temperature

![[Pasted image 20241127024652.png]]

