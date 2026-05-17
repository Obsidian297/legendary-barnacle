This is a circuit that acts as a variable voltage divider. It is a [[DC-DC Converter]]

Ideally, both the input and output voltages are constant

![[Pasted image 20260113084811.png|1003]]

The error amplifier can be an [[OpAmp]] or a [[Differential Amplifier]] (since we don't care about the output [[AC#Reactance|Impedance]] of the error amplifier)

#caveat Be very careful about the direction of the [[Feedback]], in the PMOS, we have the feedback loop connected to the positive side.

Regarding [[Power]], there are three constant power sinks:
1. OTA
2. Resistor
3. Load

When designing the LDO, we will design it based on the maximum load current, since we want it to work in a various $V_{{SG}}$ conditions. 

## Modifications to the Diagram

We will add a resistor divider, allowing us to bring $V_{{out}}, V_{{ref}}$ closer to one another. Typically, it will be in the 100s of kilohms, so that efficiency is maximised.

![[Pasted image 20260116170605.png|700]]
# Why are we using [[MOSFET]] as a current source?

 #elab 

In triode region, there is low loop gain as well as low PSRR due to low $R_{{DS}}$

Hence, we will prefer to use the pass transistor in the saturation region,

The major downside is the higher dropout, which leads to a lower efficiency.

# Pass Element


| PMOS                          | NMOS                                                                                            |
| ----------------------------- | ----------------------------------------------------------------------------------------------- |
| Better regulation performance | Easier stability design since the variations in the input voltage are passing through the drain |
| No need for charge pump       |                                                                                                 |

To ensure NMOS as a pass element, we'd need to boost the DC voltage of the OTA so that the NMOS can be in saturation. This is useful in cases where there's multiple power sources available, like both 1.8V and 3.3V




# [[Stability]]

On observing the system using [[Modelling MOS' Capacitances]], we see that there are three poles:

- 1 near the positive input of the OTA
	- Using typical values, this pole comes out to $2.5\times 10^{9}$ rad/s, which can be ignored in normal application
- 1 near the negative input of the OTA and gate of the LDO MOS
	- Typically, the LDO MOS is 1-2mm, it is quite large due to the overdrive constraints placed on it.
	- This pole comes out to 50krad/s
- 1 at the output side
	- This comes out to be around 667krad/s

When constructing the [[Bode Plot]], it turns out that in the maximum case, we get $52\degree$, which is pretty good

However, in the case where the current is minimum, we get the [[Phase]] margin as almost $0\degree$

To fix this, we will take reference from [[Basics of OpAmp Design]]. 

If we try to make the output node as the dominant pole, we will face two major disadvantages
1. Slow [[Response]]
2. Large capacitor is needed, this will need to be externally placed

Now, we will try to make the other node as the dominant pole. The [[Capacitance]] is still on the larger side, but we can use [[Miller Effect]] to make up for it. 

We see that the unity gain frequency is at $\frac{\beta g_{m,n}}{C_{C}}$

## Additional Zero

At some frequency, the output voltage becomes 0.

This comes out to $\frac{g_{m_{2}}}{C_{C}}$

For stability purposes, we aim to keep this at least 10 times the UGB.
## Using External Series Resistance of External [[Capacitance]]

All capacitors come with some resistance. This resistance adds a zero.

If we select the appropriate resistance, we can compensate for the second pole, increasing both the UGB and the phase margin (it'll be roughly 90 $\degree$ ), allowing us to perform [[Stability#Pole Zero Cancellation|Pole Zero Cancellation]]

However, the issue with this is that this is wholly dependent on the manufacturing.

An addendum on how this works, we will use a large capacitor and try to cancel the OTA pole. Also, we don't need cancellation, the pole and zero can be a fair distant apart

## [[Feedback#Buffer|Buffer]] Compensation

Here, we will make the output pole as the dominant one. We will push $\omega_{1}$ to go much further than $\omega_{2}$

We will achieve this by adding a [[MOSFETs In Analog Design|Common Drain]] stage or even an [[OpAmp]] in unity gain configuration

This works because the buffer will decrease the capacitance seen by the OTA's output, pushing the pole to be much further

# Performance of LDO

We can use many parameters to judge the performance of an LDO

## Transient [[Response]]

When the current demand from the load increases, the output voltage of the system will give an undershoot. 

This is because the pass transistor can't increase the current immediately, so the increase in current must come from the load capacitance, which means that the voltage will fall, causing an undershoot.

#caveat 
The undershoot and overshoot time can be different. This comes out because as the pass transistor's gate voltage changes, $g_{m}$ changes, causing changes in gain, which leads to changes in bandwidth, thus causing different under and overshoot time.
## Line Regulation

This refers to the change in output voltage with every change in input voltage, which here refers to the power supply, 

## Load Regulation

$$\text{Load Regulation} = \frac{\Delta V_{out}}{\Delta I_{Load}}$$

## PSRR

Or [[Power]] Supply Rejection Ratio

$$\text{PSRR} = -20\log\left( \frac{v_{out}}{v_{in}} \right)$$

We make a [[Bode Plot]] across a large variety of frequencies, allowing us to see how the rejection occurs.

This is a [[Small Signal Modelling for MOSFET|small signal parameter]]

To improve PSRR
- Improve OTA gain
- A small cap can reduce the voltage

# Cap vs Capless LDO
![[Pasted image 20260217040903.png]]
# Digital LDO

This is a [[Mixed IC Design]] 

Here, we are using multiple transistors, hook them up to a digital [[Feedback]], and we match the current coming from the transistors and the requirement from the load.

It will use a clocked [[Comparator]], which will feed the comparator's output to a [[Register]].

To match the currents, we can use [[Pulse Width Modulation]]. However, there will always be some [[Bits#Quantization Noise|Quantisation Value]]. Because of this, there will always be some ripple.

The major benefits are
1. Low voltage designs
2. Low [[Power]] consumption


The pass elements don't need to have the same size, we can give them a binary weighting, similar to a [[DAC#Voltage Division by Binary Weighted Capacitors|binary weighted capacitor DAC]]



