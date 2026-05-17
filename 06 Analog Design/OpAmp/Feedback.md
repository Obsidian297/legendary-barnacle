Feedback is when the input changes with respect to the output
# Use of Negative Feedback
#elab 

Negative feedback creates a condition of _equilibrium_ (balance). 

Positive feedback creates a condition of _hysteresis_ (the tendency to “latch” in one of two extreme states).
# Common Circuits
## Buffer
*Also called voltage follower*
![[Pasted image 20240327112402.png]]

The use of a buffer is to transport the voltage from the source to the input without incurring any loss. 

The property of high input impedance is a very desirable feature of the noninverting configuration. It enables using this circuit as a buffer amplifier to connect a source with a high impedance to a low-impedance load.

Buffers are important as they provide electrical isolation, allowing the input to pass without the external conditions of the input coming into the next electrical circuit
## Inverter 
![[Pasted image 20240327112616.png]]

Here, we have inputted a 5V DC signal. We then put this in an inverting setup, ie, $\frac{Z_{output}}{Z_{input}} = 1$ and since it is connected to the inverting pin, the final signal is inverted wrt the input signal
## Adder

![[Pasted image 20240327113120.png]]

Using [[Basics of Solving Circuits#KCL|KCL]] at the inverting pin of the OpAmp, we can say:

$I_{in} = I_{out}$
$\frac{V_1}{R_{1}}+ \frac{V_{2}}{R_{2}} = \frac{-V_{out}}{R_{out}}$ 

IE

$V_{out} = -R_{out}(\frac{V_1}{R_{1}}+ \frac{V_{2}}{R_{2}})$

Thus, depending on the values of the resistances, we can change the output.

# [[Comparator]]

![[Pasted image 20250328164513.png|600]]

