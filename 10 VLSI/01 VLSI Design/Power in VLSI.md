This looks to analyse the different components of [[Power]] in [[Digital Circuit]]

$$P_{total} = P_{{dynamic}}+P_{{static}}$$

The dynamic power only comes into effect during switching of [[Logic Gates]]. It has the following components:
- Signal Transitions
	- Logic Activity
	- Glitches
- Short circuit

The static power loss is caused by leakage. 

$$P_{{static}} = V_{DD}(I_{sub} + I_{gate}+I_{junct}+I_{{contention}})$$

- Contention current is commonly seen in [[Pseudo NMOS]] or other forms of logic where the PUN, PDN are trying to work at the same time



As seen from the [[Inverter]]'s characteristics, we are interested in minimising the transition time, since during the transition time, both the [[MOSFET]] are ON, which means that there will be a large amount of current due to the short circuit, which means there will be large power loss.

Now, as seen from [[Thermal Effects in VLSI]], we see that as the [[Temperature]] increases, the leakage power increases, which causes the temperature to increase, leading to a positive [[Feedback]] loop

## Short Circuit Current

This is the small bump in current seen when the inverter is switching

## Power Drawn By Battery

In CMOS circuits, the power is only drawn when the [[Resistor Network|PUN]] is active

## Charging of [[Capacitance]]

If we look at the inverter when the gate output rises, we see that the energy stored in the capacitor is $\frac{1}{2}C_{L}V_{DD}^2$

However the energy drawn from the supply is $C_{L}V_{{DD}}^2$

Half of the energy from $V_{{DD}}$ is dissipated in the pMOS transistor as heat, the other half is stored in the circuit

We see that there is no dependence on size of the transistor or the time taken, the energy remains the same

However, the power component is dependent on the frequency of the clock

# Activity Factor

Let $f_{sw} = \alpha f$
- If the signal is a clock, $\alpha =1$
- If the signal switches once per cycle, $\alpha=\frac{1}{2}$

$P = \alpha fCV^2$

## Activity Factor Estimation


Let $P_{i}$ be the probability that a node $i$ is 1

$\bar{P_{i}} = 1-P_{i}$

$$\alpha=P_{i} \bar{P_{i}}$$



