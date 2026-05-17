Quantity of heat in the body is proportional to the temperature of that body

1 cal = 4.2 J

Specific heat capacity is the heat absorbed by 1kg of the substance which is needed to raise its temperature by $1\degree C$

Thermal Conductivity is the rate at which heat is conducted $$\frac{\text{energy x length }}{\text{ area x time x temp. diff}}$$

Latent heat refers to the amount of heat required to convert a kilo of a substance from one phase to another 

# Rod Sensing Probe

This is very common in domestic thermostats for immersion thermostats.

Basically, using the thermal expansion coefficient, one rod expands, causing the snap action switch.

A disadvantage of this type of probe is that it isn't binary in applications, it has a range of values where it acts as a switch
# Bimetal Strip Thermometer

Here, 2 different metals are rivetted together. Du to different coefficients of thermal expansion, it bends.

It is typically used in helix form, where two metals are wrapped around in such a way that there is no lateral displacement of the spindle. This particular design results in angular rotation of the spindle 

# Resistance Thermometer

These work on [[Ohm's Law]]

The metals most used for resistance measurement are platinum, nickel and copper.

## Copper

| Pros                                    | Cons                                                                                                              |
| --------------------------------------- | ----------------------------------------------------------------------------------------------------------------- |
| Degree of purity in manufacturing       | Low resistivity, leading to the large size of sensing material                                                    |
| Reproducible resistance characteristics | Poor resistance to corrosion, leading to unstable electrical characteristics (not good in oxidising environments) |
## Platinum

| Pros                            | Cons                                                                                                                           |
| ------------------------------- | ------------------------------------------------------------------------------------------------------------------------------ |
| High coefficient of resistivity | Needs protection from contamination, especially from silica, which gets reduced to silicon (not good in reducing environments) |
| Very stable nature              |                                                                                                                                |
| Measures from 20-800K           |                                                                                                                                |
Due to these factors, Platinum is preferred

## Nickel


| Pros                                         | Cons                                        |
| -------------------------------------------- | ------------------------------------------- |
| Higher temperature coefficient than platinum | Costlier than copper, cheaper than platinum |
| Usable in -200 to 350C                       |                                             |

Nickel is used in water heating and air conditioning systems

# Thermistor

An alternative to platinum/nickel thermometers is a semiconductor composed of mixed metal oxides. These have negative temperature coefficients.

These are highly [[Instrumentation#Sensitivity|sensitive]], but non linear.

$$\alpha = \frac{-B}{T^2}$$
This leads to the following relation for resistance

$$R_{2} = R_{1}\exp(\frac{B}{T_{2}} - \frac{B}{T_{1}})$$

These are used as controller units

## Positive Temperature Coefficient Thermistor

These are used for device protection, like [[Transformer]]

![[Pasted image 20250319154532.png]]

As we can see, there is a sharp increase in resistance at $T_{C}$, where it essentially becomes an open circuit

# Thermocouple

## Seebeck Effect

This helps in measuring unknown temperature

Here, 2 dissimilar metals are soldered together. If one junction remains at room temp, and the other is at a higher temperature, current will from colder to hotter via the iron to the copper.
## Peltier Cooling

This is used in cooling of devices.

This is the flipside of the Seebeck effect, ie, current is flowing in a thermocouple, heat will be given away at one junction and cools another junction.

Peltier coefficient is the amount of heat generated per unit current per unit time. It tells us how much cooling occurs in the system.

## Thermocouple

One end of the thermocouple will be designated the hot end.

JKRST, these are the most common thermocouples

Following points must be kept in mind

- Recommended range
- Scale linearity
- Recommended atmosphere (oxidising or reducing nature)

![[Pasted image 20250424141211.png]]

# Radiation Thermometers

If we want a non-contact thermometer, we can use the property of radiation.

- Heat leaving by radiation = f(temperature)
- Wavelength by radiation = f(temperature)

A blackbody is a perfect absorptive body, with nothing being reflected in the direction of incidence. It is also a perfect radiator as well.

$$\text{emissivity} = \frac{\text{emitted radiation from given body}}{\text{emitted radiation from perfect blackbody}}|_{\text{at the same temperature}}$$

Total emissivity is defined as the sum of emissive power over the entire band of thermal radiation.

Whereas spectral emissivity is the emissivity associated with a particular band of wavelengths 

## Prevost's Theory of Heat Exchange

It states that two bodies A, B in a perfectly heat-insulated space will both be radiating and both be absorbing radiation

If A is hotter than B, B will receive more energy than it radiates, which means its temperature will increase. Likewise, A will lose more energy than it absorbs. They will lose energy until they have the same temperature.

## Blackbody Radiation

This is called Stefan-Boltzmann Law

The total power of radiant flux of all wavelengths, emitted into the frontal hemisphere by unit area of a perfectly black body is proportional to the fourth power of temperature

$$R= \sigma T^{4}$$

## Wein's Laws

$$\lambda T = const$$

The wavelength of the radiation of the maximum intensity gets shorter as the temperature rises

The actual value of the spectral radiance at the wavelength $\lambda_{m}$ is given by Wein's second law

$$\text{intensity}_{\text{peak}} = KT^5$$


## Total Radiation Thermometer

This consists of a cylindrical body, having a lens suited for a particular wavelength at one end, and electrical termination at the other end. For lower temperature measurement, we'd want a wide bandpass (du to the inverse relation between temp and wavelength)

The lens will concentrate radiation from the source to the sensor.


| Advantage                                                      | Disadvantage                                                            |
| -------------------------------------------------------------- | ----------------------------------------------------------------------- |
| Reading is independent of the distance from the source of lens | The source dimension must be large enough to cover the size of the lens |
| Provides remote measurement                                    | Not highly accurate unless you are interested with the total radiance   |
| Provides both spot and continuous measurement                  |                                                                         |

## Total Temperature Thermometer
## Pyroelectric 

Pyroelectric materials, mainly ceramics, are materials that have a permanent electric [[Dipole]].

At ambient temperature, these molecules lie randomly, leading to no net electric behaviour.

However, at higher temperature, ie, the [[Piezoelectric Effect#Curie Temperature|curie temperature]], it'll read a voltage.

We can say that the [[Polarization]] is proportional to the [[Electrostatics#Electric Field|electric field]]

We see that as the temperature increases, the electric moment of the dipole decreases. 

As we are applying an external electric field, charge gets generated on the electrodes. As the electric moment decreases, the net charge must remain constant, so the charge on the electrodes must increase

Using the [[Capacitance]] relation, we get

$$(\delta Q) = \frac{1}{C}\Omega A (\delta T)$$
## Photoelectric Radiation Thermometer

This uses [[Photoelectric Effect]], which is basically the total radiation thermometer, but replacing the thermal sensor by a [[Photodiode]]

The [[Charge Carriers]] will go the opposite direction, electrons go to n type, holes to p type.


The short wavelength end of the response band is limited by the transparency of the semiconductor material. The choice between germanium or silicon is dictated by the temperature and therefore the wavelength to be measured

Silicon: $1.1\mu m \rightarrow 0.4 \mu m$
Germanium: $1.2\mu m \rightarrow 2.5 \mu m$

Silicon is preferred due to

- Better Availability
- Better [[Response]] time to temperature

Silicon needs to be calibrated better, there needs to be an additional temperature to measure the ambient temperature, which is compensated using the temperature compensation factor

## Optical Thermometer

Optical thermometer provides a simple mean for measuring temperature in the range of 600 to 3000 degrees C

This is helpful for monitoring purposes.

Here, we change the current passing through the tungsten, which changes the colour of the wire. When the colour matches that of the object, the filament will disappear.

This is used for monitoring the temperature of metal.

We use tungsten as it can tolerate a large range of temperatures