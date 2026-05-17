Now looking at [[MOSFET]], we see that when the device is in inversion, there is a long channel formed between the source and drain. 

We aim to derive a model to understand how the device works. 

We will make the following assumptions
- The width and length of the device are much more than the fabrication limits
- The substrate is uniformly doped
- $V_{SB}, V_{DB} \geq 0$ 
- The gate current is 0
- The body current is 0
- The voltage applied from the gate is not contributing to the channel voltage

Now, we look at a point that lies in the inverted channel.

Assuming both [[Currents in Semiconductor]] are present, we get

$$I(x) = I_{drift}(x) + I_{diff}(x)$$
Since the current only exists between the source and the drain, when we integrate about $x$, we get

$$I_{DS} = I_{drift}(\psi_{s0}, \psi_{sL}) + I_{diffusion}(\psi_{s0}, \psi_{sL})$$

In weak inversion, diffusion dominates and aligns very much with the total current

In strong inversion, drift dominate and aligns very much with the total current

![[Pasted image 20250627172454.png]]

# Simplifying the Expression

![[Pasted image 20250627173043.png]]

Using [[Taylor Series]], we can approximate the square root as a straight line by expanding about a given point. We have the following choices:

- We can take the average of the two values (Body referenced model)
- We can take $\psi_{s0}$ (source referenced model)
- We can take a line parallel to the x-axis (this was done historically)

# Strong [[MOSCAP#Inversion|Inversion]] Model

Assuming strong inversion, we can neglect current due to diffusion.

We can assume $\psi_{s0} = \phi_{o}+V_{SB}$ and $\psi_{s0} = \phi_{o}+V_{GB}$
![[Pasted image 20250627175018.png]]
The above equation becomes invalid at [[MOSCAP#Pinch-off Voltage|Pinch-off Voltage]] 

We will take the strong inversion model to be

![[Pasted image 20250627174925.png]]

![[Pasted image 20250627174949.png]]

This can be simplified to 
$$

I_{DS}= \left\{
\begin{array}{ll}
      \frac{W}{L}\mu C_{ox}[(V_{GS}-V_{T})V_{DS} - \frac{V_{DS}}{2}] & V_{DS}\leq V_{DS}^{'} \\
      \frac{W}{L}\mu C_{ox}\frac{(V_{GS}-V_{T})^{2}}{2} & V_{DS}\geq V_{DS}^{'}
\end{array} 
\right. 
$$
# Weak Inversion Model

In weak inversion, the free electrons in the long channel are so few that $V_{CB}$ has no role

$$I_{DS} = \frac{W}{L}I_{M}^{'}e^\frac{V_{GS}-V_{M}}{n\phi_{t}}(1-e^{\frac{V_{DS}}{\phi_{t}}})$$

# Comparing Body referenced and Source Referenced models


| Source Referenced                                                                                    | Body Referenced                                                                  |
| ---------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- |
| Physically, the driving forces are $V_{GS},V_{DS}$                                                   | Symmetry is appealing, which is useful for analog circuits                       |
| Historically used                                                                                    | $I_{DS}$ attains saturation at $V_{DB}$                                          |
| Linearisation about source means that $V_{T}$ appears, which is widely used and extensively measured | Weak inversion is wel handled, currently design is centred around weak inversion |
| Handles velocity saturation                                                                          | Effective mobility is well handled                                               |
| Good for asymmetrical MOSFET                                                                         | Easy to make drain current constant at $V_{DS}=0$                                |
| RF Models and measurement are easy to do                                                             |                                                                                  |

# Effective Mobility

Scattering is exchange of momentum between electrons and environments. There are three types of scattering
- Phonon Scattering:  Caused by lattice vibrations
- Coulombic Scattering: Related to ions' charges
- Surface roughness

This leads to $$\mu_{surface} < \mu_{bulk}$$

In the [[General MOSFET Equation]], we assumed that mobility was constant throughout, so we had pulled it out of the integral.

However, this is not the case due to the normal [[Electrostatics#Electric Field|electric field]]'s variations

$$\mu_{eff} = \frac{1}{\frac{1}{L}\int_{0}^{L}\frac{dx}{\mu}}$$

# Early Voltage
Typically, the early voltage is large compared to the voltage of operation

![[Pasted image 20250818114438.png]]

Assuming $V_{dss} = V_{G}-V_{T}$ is not that inaccurate, but taking the second order [[Binomial Theorem]] term, we get $v_{dss} = (V_{G}-V_{T})(1-\frac{V_{G}-V_{T}}{2V_{E}})$

$$I_{ds} = I_{dss} \frac{V_{ds} + V_E}{V_{dss} + V_E}$$

# Basic Characterisation

We can heavily simplify and understand the transistor's quality using the ON/OFF current.

- ON current is defined as the current passing through the MOS when it is turned on
- OFF current is leakage current
	- This can cause a lot of issues, say you have an uncharged capacitor. Over time, it can fully charge the capacitor, changing the logic from LOW to HIGH. This can cause changes in logic, like say, mis-triggering an [[Interrupt]]

The factors that increase ON current, like $V_{T}, \mu$ also increase the OFF current.

The best reduction we can get is 60mV/dec

The transistor is quantified using the ratio of its ON/OFF current.

