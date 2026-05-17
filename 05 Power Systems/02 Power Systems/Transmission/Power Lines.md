Aluminum is preferred over copper because of

- the much lower cost and lighter weight
- larger diameter than the copper conductor of the same resistance
- lower voltage gradient at the conductor surface, ie, less [[Polarization|Corona]]


To improve the mechanical strength of the transmission lines, we use a steel core.

To identify the [[Sequence]], there will be a coloured plate at the bottom, which designates the [[Phase]]

# Modelling Power Lines
#equivalence 

[[Power]] Lines are modelled by 4 elements

- Resistance
- [[Capacitance]], which exists du to the high voltage difference between the voltage line and ground
- [[Induction]], which exists du to the [[Magnetic Circuit]]
- [[Conductor]]

All power lines are operating in balanced state and there is no need for [[Ground#Neutral Wire is not Ground|Neutral]]

We will be using [[Modelling Circuits#Lumped Circuit Model|Distributed Circuit Modelling]] du to the fact that the wavelength is comparable to the length of the circuit (See [[Ohm's Law]])



#elab 
We are neglecting shunt conductance, since that is used to provide path for leakage current from the invertor. 

This is used as the conductance is present in the shunt branch, as a path for the leakage current, and here, the conductivity of the medium is more relevant than the resistance.


## Classification 

This is dependant on the frequency of the voltage.

If the input signal is DC or very low frequency, the capacitor plays next to no role.

For 60Hz, length plays a large role

- Short (<100km)
- Medium (100-250km)
- Long (>250km)


# Two Port Network

Also called T-Network Modelling


$$V_{S}=AV_{R}+BI_{R}$$
$$I_{S} = CV_{R}+DI_{R}$$

Where

- $_{S}$ stands for sending end
- $_R$ stands for receiving end

These equations can be packaged into

$$\begin{bmatrix} V_{s} \\ I_{s}\end{bmatrix} = \begin{bmatrix}A & B \\ C & D\end{bmatrix} \begin{bmatrix}V_{R}\\I_{R}\end{bmatrix}$$


Transmission line models may be described as a two-power network. 

We can say that the matrix constants, typically [[Complex Number]], are calculated by

$A = \frac{V_{S}}{V_{R}}|_{I_{R}=0}$ (open circuit case)

$B=\frac{V_{S}}{I_{R}}|_{V_{R}=0}$

$C=\frac{I_{S}}{V_{R}}|_{I_{R}= 0}$

$D=\frac{I_{S}}{I_{R}}|_{V_{R}=0}$

$$AD-BC=1$$

We can see this is similar to [[Equivalent Circuit of Transformer]], ie, the open-short circuit tests.

If  the line is symmetrical from either end, $A=D$

Refer to [[Efficiency of Transformer#Voltage Regulation|Voltage Regulation]]

$$\% V_{regulated} = \frac{\frac{V_{s}}{|A|}-V_{L}}{V_{FL}} \times 100 $$



# Short Transmission Line

- Capacitance is neglected 
- Parameters are assumed to be neglected
- ABCD parameters:
	- $A=D=1$
	- $B=Z$
	- $C=0$
- Voltage regulation is greatest in case of lagging power factor load
- It can go negative in case of leading power factor load

# Medium Transmission Line

## Nominal $\pi$ Method

![[Pasted image 20250123092742.jpg|500]]



- Shunt admittance, usually modelled as capacitance, is included
- We are still using the lumped parameter assumption

| Nominal $\pi$         | Nominal T             |
| --------------------- | --------------------- |
| $A=D=1+\frac{ZY}{2}$  | $A=D=1+\frac{ZY}{2}$  |
| $B=Z$                 | $B=Z(1+\frac{ZY}{4})$ |
| $C=Y(1+\frac{ZY}{4})$ | $C=Y$                 |

# Long Distance Transmission

When the length of transmission line is longer than 250 km, we use long distance transmission. As the transmission length is comparable to the wavelength, we have to use distributed model.

$$\frac{dV_{x}}{dx} = zI_{x}$$
$$\frac{dI_{x}}{dx} = yV_{x}$$

Which gives

$$\frac{d^{2}V_{x}}{dx^{2}} =  zyV_{x}$$

Where 

- $z$ is the impedance per unit length
- $y$ is the admittance per unit length

This is a [[Second Order Linear ODE]]

The solutions are of the form 

$$m = \pm \sqrt{yz} = \pm \gamma$$

$\gamma$ is the propagation constant of the impedance line. 

#caveat 
Keep $y,z$ in the /km wale quantities

This leads to the following solutions

$$V_{x}= A_{1}e^{\gamma x}+A_{2}e^{-\gamma x}$$
$$I_{x}= \sqrt{\frac{y}{z}}(A_{1}e^{\gamma x}-A_{2}e^{-\gamma x})$$

$$I_{x}= \frac{1}{Z_c}(A_{1}e^{\gamma x}-A_{2}e^{-\gamma x})$$

$$Z_{C}= \sqrt{\frac{z}{y}}$$

$Z_c$ is the characteristic impedance of the transmission line

Now analysing using boundary conditions

$$V_{R} = A_{1} +A_{2}\bigg|_{x=0}$$
$$I_{R}= \frac{1}{Z_{c}}(A_{1}-A_{2})\bigg{|}_{x=0}$$

This means that the constants are

$$V_{x}=(\frac{V_{R}+Z_{C}I_{R}}{2})e^{\gamma x} + (\frac{V_{R}-Z_{C}I_{R}}{2})e^{-\gamma x}$$

Upon simplification and putting $x=l$, where $l$ is the length of the transmission line 

$$V_{S}= cosh(\gamma l)\space V_{R}+ Z_{C}sinh(\gamma l)\space I_{R}$$
$$I_{S}= \frac{1}{Z_{C}}sinh(\gamma l)\space V_{R}+cosh(\gamma l)\space I_{R}$$
Referring the the transmission line parameters

- $A=D=cosh(\gamma l)$
- $B=Z_{C}sinh(\gamma l)$
- $C=\frac{1}{Z_{C}}sinh(\gamma l)$

$$\gamma = \underbrace{\alpha}_{\text{attentuation constant}} + j\underbrace{\beta}_{\text{phase constant}}$$

$$\lambda = \frac{2\pi}{\beta} \rightarrow v = \frac{2\pi f}{\beta}$$

#caveat 
When it comes to [[Calculator]], our model cannot take cosh/sinh of a [[Complex Number]].

This means that we need to do the following 

$$cosh(\gamma l) = \frac{1}{2}(e^{\alpha  l}\angle(\beta l) + e^{-\alpha l}\angle (-\beta l))$$

and

$$sinh(\gamma l) = \frac{1}{2}(e^{\alpha  l}\angle(\beta l) - e^{-\alpha l}\angle (-\beta l))$$



# Instantaneous Voltage

$$V_{x} = \underbrace{\sqrt{2}\frac{|\bar{V_{R}} + Z_{C}\bar{I_{R}} |}{2} e^{\alpha x} cos(\omega t + \beta x + \phi_{1})}_{\text{incident wave}} + \underbrace{\sqrt{2}\frac{|\bar{V_R} - Z_{C}\bar{I_{R}} |}{2} e^{-\alpha x} cos(\omega t - \beta x + \phi_{2})}_{\text{reflected wave}}$$

Where 

- $\phi_{1}=\angle(V_{R}+Z_{C}I_{R})$ 
- $\phi_{2}=\angle (V_{R}-Z_{C}I_{R})$

Key points 

- The instantaneous voltage depends on both time and distance
- The reason why we multiply by $\sqrt{2}$ is because the above equations were made in [[Phase#Phasor|Phasor domain]]
- Since we take the receiving end as the reference, the incident wave's magnitude will be the sending voltage, ie, receiving voltage + line loss. This is also why the envelope decreases from the sending end's side as more impedance is encountered as you go along the power line
- Similarly, the reflected wave's magnitude will be the receiving voltage - line loss. This is also why the envelope decreases from the receiving end's side
- The voltage at any given point is the sum of the incident and reflected wave, similar to [[Ultrasound]]

## No Load Condition

Here, $I_{R}= 0$

- Incident and reflected voltages have the same magnitude and are in phase at receiving end
- Incident and reflected currents are with the same magnitude but out of phase with $180\degree$
- The incident and reflected currents cancel each other at receiving end of open line, but not at any other point unless the line is entirely lossless
## Why does the signal get reflected?
#elab #comeback 

This has to do with [[EMWave]]

This is linked with [[Circuit Abstraction]]
## Minimising Reflection

Here, using **Surge Impedance Loading**, all the reactive loading gets cancelled out

This occurs at $$Z_{c}=Z_{L}^{*}$$

This can be further understood using [[Basics of Solving Circuits#Thevinin's Theorem|Thevinin's Theorem]]

## Surge Impedance Loading

SIL is of a transmission line is defined the power delivered by a line to a purely resistive load equal to the surge impedance $Z_{C}$ of a line. 

It is the base for the [[Per Unit Representation]] base of power

$$SIL = \frac{V_{L}^{2}}{Z_{S}}$$

# Equivalent Circuit Model of a Long Transmission Line

## $\Pi$ model

Here, $Z \rightarrow Z', Y \rightarrow Y'$

$$Z'  = Z \frac{sinh(\gamma l)}{\gamma l}$$

$$\frac{Y'}{2} = \frac{Y}{2}\frac{tanh(\frac{\gamma l}{2})}{\frac{\gamma l}{2}}$$



## T Model

$$\frac{Z'}{2} = \frac{Z}{2} \frac{tanh(\frac{\gamma l}{2})}{}$$

# Ferranti Effect

**At no load**, ie, $I_{S}=I_{C}$, the current is entirely due to the line charging capacitative. This causes the receiving end voltage to be greater than the sending end voltage. This occurs when the transmission line is much longer than the wavelength and in lightly loaded/no load conditions

This is du to the immense amount of reactive energy stored in the [[Capacitance]], which is larger than that of the [[Induction]], causing the Ferranti Effect.

At some point, the phasor will cross $2\pi$, which means it will be along a wavelength  

![[Pasted image 20250206094229.png]]

![[Pasted image 20250209214514.png]]
## How to mitigate this?

We add a shunt inductance, whose connection we will turn on and off.

It will be connected in star connection

# [[Power Transmission]] through a Two Bus System

Taking $V_{R}$ as reference

$$S_{R}= P_{R} + jQ_{R} = V_{R}I_{R}^{*}$$
$$S_{R}= |V_{R}|\frac{|V_{S}|\angle(-\delta) - |AV_{R}|\angle{-\alpha}}{|B|\angle(-\beta)}$$

Note that $\alpha, \beta$ are not the components of $\gamma$, they are just the angles of transmission line parameters $A, B$

Breaking down the components, we see that $P_{R}$ will be maximum if $\beta = \delta$


$$P_{R}^{max} = \frac{|V_{S}V_{R}|}{|B|} - \frac{|AV_{R}^{2}|}{|B|}cos(\beta - \alpha)$$

To draw maximum active power, this much reactive power is needed and is leading in nature

$$Q_{R}= -\frac{|A||V_{R}|^{2}}{|B|}sin(\beta-\alpha)$$

The only variable that we can control is $\delta$, the angle between the two voltages

