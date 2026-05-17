$\eta = \frac{P_{out}}{P_{out} + P_{L}}$

Where $P_{L}$ consists of [[Ohm's Law|Ohmic Loss]] and [[Core]] losses

Core losses consists of [[Core#AC Magnetization|Hysteresis]] and [[Motional EMF#Eddy's Current|Eddy Current Losses]]


# Condition for Maximum Efficiency 
1) Find expression regarding the [[power]]
   
   $\eta = \frac{V_{2}I_{2}cos(\phi_{2})}{V_{2}I_{2}cos(\phi_{2}) + P_{core} + I_{2}^{2}R}$ 
   
2) Differentiate with respect to $I_{2}$


$I_{2} = \sqrt{\frac{P_{core}}{R}}$

[[Power#Power Factor|power factor]] refers to real power, while the efficiency refers to how much power can actually be drawn from the apparatus.

Once we have applied a resistive load, we switch the units of power from $VA$ to $W$, ie, [[Power#Apparent Power|Apparent Power]]


Generally, rated [[Ohm's Law|Ohmic]] loss is $50                                                   W$. 

Else, 
- find the core loss using OC Test 
- Ohmic loss using SC Test.

To find percentage of loading, we solve $(P_{core}) = k^{2}(Loss_{Rated})$

Where $k$ is the percentage of loading.

With change in loading, voltage drops du to internal impedance of the transformer causes a drop in the voltage.

## OC Test

$cos\phi = \frac{W_o}{V_{o}I_{o}}$

Using this, we can find out more aspects of [[Equivalent Circuit of Transformer]], ie, $R_{O}, X_{O}$

## SC Test

$R_{e} = \frac{W_{S}}{I_{S}^{2}}$

$Z_{e}= \frac{V_{S}}{I_{S}}$


# Voltage Regulation

This is the change in secondary terminal voltage from no load to full load at a specific power factor of load

Voltage regulation is a process of controlling the output voltage of an electrical system to maintain it within the specified range. This ensures that connected devices receive a stable voltage.

$$\% V_{regulated} = \frac{V_{NL}-V_{L}}{V_{NL}} \times 100 = \frac{I_{full load}(R_{02}cos\phi - X_{02}sin\phi)}{V_{rated}}$$

For leading power factor, the sign is negative.

**Generation vs. Voltage Rise**: Generation refers to the active production of power, typically through a generator or another energy source. Negative voltage regulation is instead about reactive power compensation:

- A leading power factor (capacitive load) can supply reactive power back to the system, but this does not equate to active power generation.
- The voltage rise is due to the interaction between the load's reactive power and the system's impedance

