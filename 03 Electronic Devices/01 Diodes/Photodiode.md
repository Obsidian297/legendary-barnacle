#application 

A photodiode is a [[Diode]] who reacts to light.

We like to use [[Energy Gap|indirect semiconductor]] since they have a larger bandgap, which allows them to detect visible light.

$$I = \underbrace{I_{o}\left(e^{\frac{V_{A}}{V_{T}}}-1\right)}_{dark\space current}- \underbrace{I_{opt}}_{light current}$$
$$G_{opt} = \frac{\Delta n}{\tau_{p}}
$$$$I_{opt} = \frac{q \Delta n}{\tau_{p}} LA$$
$$\frac{I_{opt}}{A} = J_{opt} = qG_{opt}L$$

Whatever [[Currents in Semiconductor]] we see, it will need to travel the length of circuit. This means that the resistance of the diode changes.

We can change the optical current by increasing the photon absorption length. To increase the length of absorption without changing the depletion width, we can add an intrinsic semiconductor [[Junction#P-Intrinsic-N|thus forming a PIN junction]]

Photovoltaic operation is where we operate the diode

In Reverse Bias/Generation region, **optical $\rightarrow$ electrical**

In Forward Bias, **electrical $\rightarrow$ optical**

# Solar Cell


![[Pasted image 20241021144415.png|500]]

$Current = I_{o}(e^{\frac{V}{V_{T}}}-1)-I_{opt}$


- Short Circuit $\rightarrow V= 0, I_{opt}$
- Open circuit $\rightarrow I = 0, V = V_{T}ln(1+\frac{I_{opt}}{I_{o}})$

Ways to judge how good the solar cell is 
- Fill Factor: $\frac{I_{m}V_{m}}{I_{sc}V_{oc}}$
- Efficiency: $\frac{V_{m}I_{m}}{P_{in}}$
- Gain: $\frac{\tau_{p}}{t_{r}}(1+\frac{\mu_{p}}{\mu_{n}})$


## Reasons why efficiency is so bad
- Limited [[Energy Gap]]
- All sun needs to go on the depletion width
- Diode has limiting cases, need to refer to [[IV Characteristics]]

## Increasing Efficiency

- Stacking multiple solar cells of different materials, to make full use of the sun's spectrum

# LED vs LASER

#comeback 

| LED | LASER             |
| --- | ----------------- |
|     | Single Wavelength |
|     |                   |

## [[IV Characteristics]] of LEDs

Here, the recombination region is used. We operate the diode in forward bias, since that's when recombination happens.

This recombination current generates the photons

Now, there is a catch. As we are operating in forward bias, it will decrease our depletion width. This means that the [[Charge Carriers]] will spend less time there, meaning that there will be less recombination current there.

To remedy this, we use hetero[[Junction]], adding some traps in the depletion width.

![[Pasted image 20241126235804.png]]

# How does Photodiode even work?

As seen from [[Diode#Voltage Across a Diode|voltage across a diode]], the photodiode would give 0 voltage and it should not generate any voltage.

However, that fact only holds tru if we are in equilibrium.

If we provide external energy, ie, the solar energy, the fermi levels go into quasi-static levels, and a voltage is formed

# Configurations

We can have 2 configurations for parallel LED combinations:
- Common Anode, where the current is sunk
- Common Cathode, where the current is sourced

