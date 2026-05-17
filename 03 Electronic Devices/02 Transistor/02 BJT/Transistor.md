Transistor differs from [[Diode]] as it is a 3 terminal device.

The three terminals are

- Voltage
- Ground
- User-controlled

![[Pasted image 20241119164722.png]]

The arrow goes $p \rightarrow n$
## 2 [[Diode]] = Transistor???

#Sources 
https://electronics.stackexchange.com/questions/92131/transistorbjt-as-two-diodes


No, the key point is that the 2 n transistor share the same p base, which allows [[Charge Carriers]] to diffuse

This is where transistor differs from 2 back to back diodes

Taking an npn transistor, we'd want the p region to be very small, thus, decreasing the recombination current

Shouldn't the charge carriers be able to cross the metal? 

Here's where concepts from [[Schottky Diode]] come in, the charge carriers diffuse 
# How [[Energy Gap]] changes with [[Voltage Application]]

![[Pasted image 20241028150122.png]]
![[Pasted image 20241127093926.png|700]]

The Biasing is measured from Base, ie, $V_{BE},V_{BC}$
# [[Electrostatics]] of Transistor

![[Pasted image 20241028150945.png]]




# How to make a more efficient BJT?

We do that by

- The Base length needs to be small
- Base needs to be lightly doped, reducing recombination. Recombination needs to be as less as possible as otherwise, the current gain gets minimised
- Emitter and Collector need to be highly doped
- the Base length needs to be in the proper Goldilocks zone where upon applying voltage, the depletion regions merge to simulate ON and that there is enough separation to simulate OFF

## Analysing the current in BJT

$$
I_{E}= I_{E_{n}}+I_{E_{p}}
$$
$$I_{C}=I_{C_{n}} + I_{C_{p}}$$
$$I_{B}= I_{E_{P}}+I_{C_{P}}+I_{recom}$$

As number of holes will be less in emitter and collector du to high doping, we can say that

$I_{B} = I_{E_{P}}, I_{C}= I_{C_{N}}$

As both are [[Currents in Semiconductor#Diffusion|diffusion currents]], applying the equation and neglecting the terms due to direction of bias

$I_{B}= \frac{qD_{p}p_{n_{o}}}{L_{E}}e^{\frac{V_{BE}}{V_{T}}}$

$I_{C}= \frac{qD_{p}n_{p_{o}}}{L_{B}}e^{\frac{V_{BE}}{V_{T}}}$


Current gain = $\beta = \frac{I_{C}}{I_{B}}=\frac{D_{n}n_{p_{o}}L_{E}}{D_{P}p_{n_{o}} L_{B}} = \frac{D_{n}}{D_{p}}\frac{L_{E}}{L_{B}}\frac{N_{D}}{N_{E}}$

$$I_{E} = I_{C}+I_{B}$$


# Performance Parameters of BJT

1) Current Gain:
	1) CE Config = $\frac{O/P}{I/P} = I_{C}/I_{B}=\beta$ 
	2) CB Config = $\frac{I_{C}}{I_{E}}= \alpha$
$$\alpha = \frac{\beta}{\beta +1}$$

2) Emitter Efficiency:
	1) $\frac{I_{EN}}{I_{E}} = \frac{I_{EN}}{I_{E_{n}}+I_{E_{p}}} = \gamma$

This is measure of how much current is moving out of the diode to how much current is entering emitter/base junction

3) Base Transport Factor
$\beta_{T}= \frac{I_{C, enjected}}{I_{E, enjected}}$

5) Emitter Injection:
	1) $\alpha_{T}=\frac{I_{C_{n}}}{I_{E_{n}}}$   
6) Transconductance:
	1) $g = \frac{\Delta I_{Out}}{\Delta V_{In}}$


# BJT Config

![[Pasted image 20241103102955.png]]

# [[IV Characteristics]] of Transistor

![[Pasted image 20241119170334.png]]
Pinchoff is when the transistor drain current reaches the saturation value.
# Non Ideality

- Punchthrough: here, the depletion regions merge. This leads to the thermal breakdown of the device
- Early Effect: the effective width of the base decreases as the collector-base voltage  increases. This results in an increase in the collector current even when the base-emitter voltage  is constant
- Current Crowding

