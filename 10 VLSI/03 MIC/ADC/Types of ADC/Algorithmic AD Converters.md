These are similar to [[Successive Approximation ADC]]. However, instead of dividing the $V_{Ref}$ at every step, it multiplies the residu by 2 and use the same $V_{Ref}$ for each step.

The advantage is that we are never confusing our residu with [[Noise]] since we are amplifying our signal by a decent gain each time.

However, there is a major catch, we need the gain to be exactly 2, else that error in multiplication keeps creeping up

- Initially, the [[Comparator]] will compare the valu to $V_{Ref}/2$
	- If it's high, we will subtract the input by $V_{Ref}/2$
	- Else, we subtract 0
- Now, we run it through a [[Sample and Hold Circuit]] and then multiply by 2
- Now, it repeats


Now, this is a slow converter, however, there is potential for [[Pipelining]]
 

Here, we don't reduce the complexity, we can have the first stage find the residue of the first bit, pass that on to the next stage, while the first stage handles the next bit

# Basic Pipeline Architecture

Pipelining is used when high sampling rate and high throughput is needed

The sampling rate is only dependent on the comparator's speed

We can convert the diagram to the following

- Vin
- In a feedback loop with an [[ADC]] followed by a [[DAC]]
- Now, we subtract the actual input with the interpreted input, which gives us the residu

This is another perspective on how to see the switch. This perspective allows us to make a more complex circuits
## Bipolar Case

Now, our input ranges from $+V_{REF}\rightarrow -V_{REF}$

The input is compared to 0V

The scaled residue is generated as $2V_{in}-DV_{ref}$

## Implementation

We will use 2 [[OpAmp]] along with [[Capacitance]] and [[CMOS Design#Transmission Gate|Transmission Gate]]

We get $V_{out} = 2V_{in}-DV_{{ref}}$ assuming both the capacitances are equal

Actually, it comes out to $V_{{out}} = \frac{C_{1}+C_{2}}{C_{1}}V_{in} + \frac{C_{2}}{C_{1}}V_{REF}$

#comeback Insert the graph

Applying the mean value theorem, we see that from the transition from - to +, the residu crosses 0

Now, let's check what happens if our [[Comparator]] has a small offset

- The residu continues to increase past 0
- The residue before the trip point will be greater than Vref, while after the trip point, it will be greater than -Vref
- This greater value than Vref causes the $\delta$ increase to be greater than the input
- Since our residue contains the information about the input signal, we lose information unless we correct it

1 bit isn't providing sufficient robustness, we need to increase our effective number of bits

Instead, we use 1.5 [[Bits]] resolution

- We have split it into 3 intervals
	- $\left( -V_{ref},-\frac{V_{ref}}{4} \right)$ corresponds to $D=-1$
	- $( -\frac{V_{ref}}{4}, \frac{V_{ref}}{4})$ corresponds to $D = 0$
	- $( \frac{V_{ref}}{4}, V_{ref})$ corresponds to $D=1$
- This $\frac{V_{ref}}{4}$ gives us very good offset protection
- Now, we will feed the comparator output to a [[Decoder]] and then select the voltage that we want to subtract
- The jump du to the discontinuity is now $V_{ref}$, not $2V_{ref}$
- Now, if we include offset, we see that the drop is still $V_{Ref}$
- Regardless of the offset at one or both the comparators, we see that the endpoints' residue still corresponds to the max range

This is great for handling comparator's offset. However, there, are many other sources of errors:
- Charge injection
- Opamp's offset
- capacitor mismatch

# Comparing with [[Flash Converter#Semi-flash|Semi-Flash]]

When we take a look at the semi-flash architecture, we see that it is very similar to the pipelined ADC. 

In fact, the algorithmic ADC is a generalised semi-flash.

Here are some discussion points:
- The flash converter is much more expensive
- The algoADC provides the same throughput despite having much less [[Power]] requirements 

# Capacitor Mismatch



$$V_{out} = (2+\alpha)V_{{in}} - (1+\alpha)D\cdot V_{{ref}}$$

In the analog domain, if $\alpha$ is know, we can correct the error by subtracting the analog voltage from the output. We can correct in the digital domain by representing $V_{in}$ in digital domain.

We'll add 1-2 more stages to avoid quantisation errors.

At the extremes, the output is the same

Here is the process:

- Apply $Vref$ to $C_{1}$ and 0 to $C_{2}$
- Now we force $D=1$ and switch the voltages
- $V_{{out}} = -\alpha V_{ref}$

**We begin corrections from the last stage.**
Once the last stage has been corrected, the one before it can be calibrated and corrected assuming the following stage(s) to be correct.
This is repeated till we reach the first stage.
In practice, correction is necessary for only a few bits from the MSB end.
To avoid quantization error in evaluation of correction terms, one or two additional
stages are added to the pipeline.