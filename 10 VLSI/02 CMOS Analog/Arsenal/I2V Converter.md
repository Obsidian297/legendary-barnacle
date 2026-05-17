# Diode Connection

Here, we take a [[MOSFET]], and we short the Gate and Drain

- We can't short G, S since we need $V_{GS}>0$ to overcome the [[MOSCAP]]
- We can't short D, S since we need current through flow through the channel

This allows us to essentially transform the MOS into a resistor, whose resistance is the parallel combination of $r_{o}, \frac{1}{g_{m}}$


# Current to Voltage Conversion

If I have a constant current running through the MOS, I will see a voltage generated across the transistor, allowing me to convert current into voltage

![[Pasted image 20250827193657.png]]

Using the equations for [[MOSFET]], we can easily see that by flowing some current, we get the output voltage.

There are 2 limitations to this structure

- The overdrive voltage
- The output resistance is low
## Improving the circuit

We see that due to the presence of the channel length modulation effect, the current will not be constant.

We can add a resistor in series with the SOURCE terminal, allowing us to use [[Feedback]].

This degenerates the current, but allows for a flatter output, helping us slowly overcome the CLM effect.

However, this resistor causes an increase in the voltage required for SATURATION, which limits our swing.

If we go for a larger resistor, CLM can be overcome more. However, this decreases the range that we can use

What we can do is add another MOS in series, forming a cascode structure

![[Pasted image 20250827195119.png]]

This increases the output resistance to $g_{m}{r_{o}}_{1}{r_{o}}_{2}$ 