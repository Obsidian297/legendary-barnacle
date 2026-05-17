These are the fastest type of [[ADC]], it gives the the answer in 1 clock cycle.

This uses a series of [[Comparator]], each with different $V_{ref}$, achieved by using a resistor chain, giving us thermometer code, which is converted to binary using the encoder.

This is called thermometer code as when the largest $V_{Ref}$ goes 1, all the comparators before it goes 1 as well.

Flash are very fast, but are limited by the [[Capacitance]] load that each of the comparators.

Here, we use multiple [[Feedback#Comparator|comparators]] (specifically, as many comparators as there are steps -1, one of the references is ground) that compare the input with a fixed reference level.

Then, using a [[Decoder#Priority Encoder|priority encoder]], we will take the inputs from the comparators and output what the digitally converted value is

![[Pasted image 20250328164059.png]]

## Hardware Requirements

For a $n$ bit converter, we need
- $2^{n}-1$ [[Comparator]]
- $2^{n}$ resistors
- $2^{n}$ input ports for [[Decoder|Encoder]]


# Semi-flash

Here, we concatenate the ADC, using sparkle code. The first voltage that lights up, we take that voltage, amplify it and then use that again

# Comparison with [[Successive Approximation ADC]]

- Flash ADCs are typically limited to around 8 bits, while SAR can resolve 16 bits
- [[Power]] consumption in SAR is much lower
- SAR architecture is much cheaper

