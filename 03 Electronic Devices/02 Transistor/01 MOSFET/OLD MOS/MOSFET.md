A MOSFET/Metal Oxide [[Transistor]] uses the [[Electrostatics#Electric Field|electric field]] and the  [[Conductor]] properties to modify the [[Energy Gap]] 

The MOSFET's unique in the fact that when we apply a voltage on the metal, the oxide will only allow the field to act as the base voltage.

![[Pasted image 20241120122549.png]]

NMOS has arrow from Gate to Source, it is equivalent to NPN transistor
# MOS I/O Characteristics

![[Pasted image 20241120023251.png]]

# MOSFET [[IV Characteristics]]

![[Power-MOSFET-Output-Characteristics.webp]]

- Cutoff: OFF state ($V_{GS}<V_{TH}$)
- Ohmic: [[Amplifier]] for digital
- Saturation: [[Amplifier]] for analog

MOS is in saturation when 

$$V_{GS}>V_{TH}$$
$$V_{DS} > V_{GS}-V_{TH}$$
# [[Voltage Application]]




Threshold voltage is the voltage at which the number of [[Charge Carriers]] is equal on both sides.

$$\Phi_{B} = KTln(p/n_{i})$$

$\psi_{Si} = 2\phi_{B}$

$\Psi_{Si}$ (bending of the [[Energy Gap]], potential experienced at the surface)

$V_{G}=V_{OX}+V_{Si} = V_{Ox}+2\phi_{B}$

Now, we can view this side of the MOSFET as [[Capacitance]]

$V_{Ox}= \frac{Q_{Ox}}{C_{Ox }} = \frac{qN_{a}}{C_{Ox}}\sqrt{\frac{2 \epsilon (2\phi_{B})}{qN_{A}}}$

# Cap Voltage Measurement

Here, we use a combination of [[AC]] and DC to measure the capacitance of the device.

Using DC to bias the MOSFET, similar to how we did it in [[Amplifier#Amplifier Saturation|Amplifier Saturation]]

![[Pasted image 20241119204003.png]]

Deep depletion is achieved when a negative voltage that exceeds $V_{bi}$ is applied to the gate

#caveat 
The C-V graph for MOSCAP and MOSFET are the same, except for when it comes to inversion.

In MOSFET, due to the additional charge reservoirs, in the high frequency condition, the effective capacitance slowly reaches $C_{ox}$ as the charge injection in forward biased junction is much faster than the thermal generation in MOSCAP

![[Pasted image 20241120000913.png|600]]

## Accumulation

This is a simple capacitor

## Depletion

This is basically 2 capacitors in series.

## Inversion

The capacitance nature depends on the frequency, since here, there's an additional factor of recombination

If the AC frequency is lower than the recombination, then the situation is similar to the accumulation scene

Else, it's like the depletion scene.

Deep depletion is when both DC increases quickly and the AC frequency is high, here, the minority charge carriers don't get time to travel

# Flatband Voltage

Flatband voltage is the voltage applied to the gate electrode of a semiconductor that results in a flat energy band.

If there's no charge on the oxide, it's equal to $V_{Th}$

![[Pasted image 20241119220946.png]]

# An overview of the [[Electrostatics]]

[[Currents in Semiconductor#Drift|Drift]] occurs after threshold voltage, while [[Currents in Semiconductor#Diffusion|Diffusion]] before.

The voltage that affects the current in the drain is is not the total applied voltage, some voltage goes to the oxide. Only the voltage that goes to the Silicon changes the current, which can be found out by splitting the voltage across the [[Capacitance]]

The subthreshold slope is given by $$SS=V_{T}ln(10)[1+\frac{C_{dep}}{C_{ox}}]$$

To make faster MOSFETs, we have to reduce the SS, this can be done by decreasing $C_{dep}$ or increasing $C_{ox}$

# Characteristics of Transistors

$$I_{D}=\frac{1}{2}\mu_{n}C_{ox}\frac{W}{L}(V_{GS}-V_{T})^2$$

1) Speed; $I_{D}\uparrow$
2) Area; $A=WL$;$A\downarrow;L\downarrow$


$I_{D}\uparrow \rightarrow\mu_{n}\uparrow;C_{ox}\uparrow;W\uparrow;L\downarrow$



$$I_{ON} = \mu_{n}C_{ox}\frac{W}{L}(V_{GS}-V_{TH})^2$$
$$I_{OFF} = I_{o}e^{\frac{V_{S}}{V_{T}}}$$

The difference between them is a subthreshold slope

When we use [[MOSFET]] as a switch, we are looking at the following parameters:
## Changing $V_{TH}$

![[Pasted image 20241119220304.png]]

Here, if we decrease $V_{TH}$, our speed increases as our $I_{ON}$ increases, but our standby power also increases. (since both $I_{OFF}, I_{ON}$ increase)

Increasing $V_{TH}$ decreases standby power, but our switch speed decreases.

To change $I_{OFF}, I_{ON}$, we can do the following

![[Pasted image 20241120120908.png]]

#application 

Advancements in MOSFET designs have led to the following types

- SOIFET: Silicon on Insulator: This decreases $C_{dep}$, decreasing $I_{off}$
- FINFET/GAAFET: This covers the Silicon in $C_{ox}$, increasing parallel connections, decreasing $I_{OFF}$


## Changing $C_{ox}$

Here, $C_{OX}$ is more or less fixed for a given material. Thickness of the oxide can only go down so much.

## Changing Length

This is the only parameter that we can really change.

If we decrease the length by $K$, we have to increase doping by $K$, as given by [[Understanding Electronic Devices]]

![[Pasted image 20241120115523.png]]

# Leakages in MOSFET

1) Subthreshold Leakage Current (mitigated by increasing $C_{Ox}$ or increasing $\epsilon_{ox}$)
2) Drain Leakage
3) Gate Leakage (mitigated by increasing $t_{ox}$)
4) Gate Induced Gate Leakage

## Drain Leakage

This is also called subthreshold leakage. It is proportional to the gate voltage. It happens before channel formation in MOSFET


$I_{d} \propto exp(\frac{V_{GS}}{nV_{t}})$
# Body Effect

We assume body and source to be separate. However, if we assume the body and source to be different, now, we have separate characteristics of the threshold voltage.

# Short Current Effect


# Body Diode

This is an unintentional aspect of the MOS' structure. 

In NMOS, it goes from Source to Drain

