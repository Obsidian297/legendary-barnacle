#cheatsheet 

# [[Charge Carriers]]

## Number of free electrons

$$N(E) = \frac{1}{2 \pi^{2}} (\frac{2m_{o}}{\hbar^{2}})^{\frac{3}{2}} \sqrt{E-E_{O}}$$

## Number of electrons near conduction band

$$N(E) = \frac{1}{2 \pi^{2}} (\frac{2m_{e}^{*}}{\hbar^{2}})^{\frac{3}{2}} \sqrt{E-E_{c}}$$
## Number of holes near the valence band

$$N(E) = \frac{1}{2 \pi^{2}} (\frac{2m_{h}^{*}}{\hbar^{2}})^{\frac{3}{2}} \sqrt{E_{V}-E}$$

## Fermi Level

$$f(E)= \frac{1}{1+e^{\frac{E-E_{F}}{kT}}}$$
## Total electron concentration in CB

$$n_{o} = 2 (\frac{m_{e}^{*}kT}{2 \pi \hbar^{2}})^{\frac{3}{2}} e^{-\frac{E_{C}-E_{F}}{kT}}$$
$$n_{o}=n_{i}e^{\frac{E_{F}-E_{i}}{kT}}$$


## Total holes concentration in VB

$$p_{o} = 2 (\frac{m_{h}^{*}kT}{2 \pi \hbar^{2}})^{\frac{3}{2}} e^{-\frac{E_{F}-E_{V}}{kT}}$$
$$n_{o}=n_{i}e^{\frac{E_{i}-E_{F}}{kT}}$$

## Total Charge Carrier

$$n_{o}p_{o}=n_{i}^{2} = N_{C}N_{V}e^{-\frac{E_{G}}{kT}}$$
When the temperature changes, don't forget that 
## Difference between intrinsic and fermi level

Taking n type semiconductor

$$E_{F}- E_{i} = kT\space ln(\frac{n_{o}}{n_{i}})$$

Keep in mind, the denominator is the intrinsic concentration

## Charge Compensation in Semiconductor

$$n_{o} = \frac{N_{d}-N_{a}}{2} + \sqrt{\frac{(N_{d}-N_{a})^{2}}{2} + n_{i}^{2}}$$

## Charge Carrier vs Temperature

![[Pasted image 20240929104010.png]]

# [[Currents in Semiconductor]]

## Saturation Velocity


## Mobility

$$v = \mu E$$

$$\mu = \frac{q \tau}{m^{*}}$$

$$\frac{1}{\mu_{total}} = \frac{1}{\mu_{impurity}} + \frac{1}{\mu_{temperature}}$$
## Current Density

### From [[Ohm's Law]]

$$J = \sigma E$$

$$J_{Total} = J_{e}+ J_{h} = q (n \mu_{e} + p \mu_{h})E$$

## Diffusion

$$J_{diff} = J_{e} + J_{h} = q \frac{\partial n}{\partial x}(D_{n}- D_{p})$$

## Einstein's Relationship

$$\frac{D}{\mu} = \frac{kT}{q}$$
## Total Current

$$I_{total} = I_{drift} + I_{diffusion} = I_{o}(e^{\frac{V_{A}}{V_{T}}} -1)$$



# [[Voltage Application]]

## Depletion Width

$$W = \sqrt{\frac{2 \epsilon \Delta V_{C}}{q} (\frac{1}{N_{A}}+\frac{1}{N_D})}$$
$$W = x_{p}+x_{n}$$

$$x_{p} = W \frac{N_{A}}{N_{A}+N_{D}}$$

## Built-In Voltage

$$V_{bi} = V_{T}ln(\frac{N_{A} N_{D}}{n_{i}^{2}})$$

Max built-in voltage = [[Energy Gap]]

## Minority Carriers

$$n_{p_{o}} = n_{n_{o}}e^{\frac{-V_{bi}}{V_{T}}}$$

## Drift Current across Junction

For $V>0$

$$J = \frac{J_{o}}{exp(\frac{V_{A}}{V_{T}})}$$

## Junction Capacitance

$$C=\frac{\epsilon A}{W(V_{a})}$$

# [[IV Characteristics]]
