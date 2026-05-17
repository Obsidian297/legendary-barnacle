This page discusses about common source [[MOSFET]] [[Amplifier]]. This can be used as a linear transconductance amplifier

For linear amplification, $v_{gs} << 2(V_{GS}-V_{tn})$ 

$$i_{ds} = \underbrace{k_{n}V_{ov}}_{g_{m} = \text{transconductance}}V_{gs}$$

Relate this to [[Small Signal Modelling for MOSFET#Transconductance|transconductance]]

The output current will be the combination of the large signal and the small signal.

We have converted the input voltage signal into a current signal. To get a voltage signal, we will pass the current through a resistor. The output is$$v_{ds} = -(g_{m}R_{D})v_{gs}$$

#elab 
Why are we seeing a phase difference?

This comes from the fact that the voltage we are measuring is $V_{DD}-\text{some drop}$

That drop comes from the $i_{ds}$

The higher the $i_{ds}$, more the drop across the resistor $R_{D}$, hence, the smaller valu we see.

Due to this inverse relation, we see the minus sign

# Selecting Q-Point

Here, this refers to the relation between the d

![[Pasted image 20250820094610.png]]

If we increase our voltage more, we get more gain.

However, this is tru till a point. Afterwards, the MOSFET will switch over into linear region and can no longer be used as an amplifier

We might be tempted to use a smaller $R_{D}$, however, we see a steeper slope. This can lead to the small signal clipping past $V_{DD}$
## Gain

- Interestingly, increasing $V_{ov}$ doesn't increase gain
	- Changing $V_{ov}$ changes the bias point, which can change the gain
	- 
# Other configurations?

- Common Gate Configuration has good gain, but its input impedance is finite
- Common Drain Configuration has low gain, but high input impedance, hence it can be used like a [[Feedback#Buffer|Buffer]]


# Common Gate Configuration

No small signal will be applied at the GATE

The gain is $g_{m}R_{D}$

We see that the input and output are in [[Phase]], unlike that in CSA
# Why do we need the amplifier to be in saturation?

We want the amplifier to act as a voltage controlled current source.

#comeback 


