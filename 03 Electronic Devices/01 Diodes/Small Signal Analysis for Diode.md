![[Pasted image 20240327134055.png]]

$V_{ON}$ is referred to as a Diode Drop, ie, the voltage drop across an activated diode

# Current through a Diode 

$I_{D} = I_{S}(e^{\frac{qV_{D}}{nkT}}-1) = I_{S}(e^{\frac{V_{D}}{nV_{T}}}-1)$ 

Where
- $I_D$ is the current currently through the diode
- $I_S$ is the saturation current of the diode
- $q$ is the charge of the electron
- $V_D$ is the voltage applied across the diode
- $n$ is the emission coefficient
- $k$ is the Boltzmann constant
- $T$ is the junction temperature

$\frac{kT}{q}$ can be written as $V_T$, which is called the [[Energy Gap#Thermal Excitation|thermal]] voltage


#application
This formula, using [[OpAmp]] , can be used in logarithmic amplifiers, which have a multitude of applications like multiplying signals

![[Pasted image 20240327143525.png]]

Applying [[Basics of Solving Circuits#KCL|KCL]], the expression for $V_{o}$ is

$V_{o} = - nV_{T} \space ln(\frac{V_{i}}{R_{i}I_{s}})$ 

Reversing the position of the diode and the resistor gives an exponential output

# Applying Small Signal

A common small signal is a large DC voltage alongside a small AC voltage, say $V(t) = V_{Bias} + V_{Info}(t)$ 

#caveat 
It is important to note that the fluctuations caused by the AC component aren't big enough to shift the diode's behavior from conducting to non conducting. 

These AC shifts are referred to as **Ripples**

This fact is helpful in creating [[Common Diode Circuits#Regulator|Regulator]] circuits

The strategy to analyze the circuit is as follows

1) DC analysis
		So here, we take a look at the circuit and only analyse via the DC components
2) AC analysis 
		Here, we analyse the AC component alongside the DC component
3) Small Signal Analysis (AC + DC components)
		Here, we use the [[Taylor Series]] assuming that the exponential term is quite small and then we proceed with the analysis

## Simple Small Signal Analysis

![[Pasted image 20240327150639.png]]

So following the steps of Small Signal Analysis

1) First, taking a look at the DC component
			$I_{D} = I_{S}e^{\frac{V_{D}}{n V_{T}}}$
1) Next, we look at the AC component alongside the AC component
			$i_{D}(t) = I_{S}e^{\frac{V_{D}+ v_{D}}{nV_{T}}} = I_{D} e^{\frac{v_{D}(t)}{nV_T}}$
1) Finally, we assume that the exponential term is quite small, allowing us to use the [[Taylor Series]] expansion
			$i_{D}(t) = I_{D}+ \frac{I_{D}}{nV_{T}}v_{D}(t)$

From this analysis, we notice a very interesting thing, the signal component of the final term, $\frac{I_{D}}{nV_{T}}v_{D}(t)$, for small AC fluctuations, the diode simply acts as a resistance.

This is referred to as the Incremental Resistance of the Diode, with 
resistance as shown below

$r_{d}= \frac{nV_{T}}{I_{D}}$

This tells us that the resistance that the AC component sees is inversely proportional to the DC component applied to the circuit.

#elab 
The word incremental is used to show that for small increments of voltage, we have a small increment of conductance
