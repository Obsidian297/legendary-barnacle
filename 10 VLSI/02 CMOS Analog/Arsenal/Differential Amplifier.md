As seen from [[Data Signal Handling#Differential signal|here]], we see that cross-talk is a massive issue whenever we are dealing with [[Signals]]

To handle [[Noise]], we can take subtract the same signal, which is out of [[Phase]]

#caveat How to generate the differential?
One way is to take the centre tapped [[Transformer]], allowing us to have the negatives of a given signal

We want both [[MOSFET]] to be as identical as possible.

The biasing that we are applying to both is called $V_{CM}$, stands for Common Mode. Assuming perfect [[Matching]], we would be able to fully reject the common mode input. This can even cancel out the supply side noise

The difference between the two output voltages is $-2g_{m}R_{D}v_{d}$

The difference between the two input voltages is $2v_{d}$

# Synthesising Differential Pair

Making a differential pair is quite hard because of [[Matching]]

One thing that we can do for more robust design is shorting the drains of the two MOS and adding a current source. 

![[Pasted image 20250910090557.png]]

#caveat 
If we directly add two current sources, one to each MOS, we end up completely nullify our [[Small Signal Modelling for MOSFET]] because the current source will not allow any small signal changes in the current.

Hence, using the differential nature of our amplifier, we can have just one current source, and this does allow small signal changes, because the one half will be having some small signal $ids$, while the other half will be having $-ids$

We also see that the small signal current is (ideally) circulating between the differential pair.

# Small Signal Modelling

We will use the [[Principle of Superposition]] to do the small signal modelling on one half.

One interesting thing we notice while making the small signal model is that the common source of the diffamp is grounded for small signals

The small signal gain for differential signals is $-g_{m}R_{D}$

## Common Mode Analysis

Here, we will not be ignoring CLM

When making the small signal here, we see that the common source will be at $v_{cm}$

We see that this is a Common Source [[MOSFET Amplifier]] with source degeneration

We can define the common mode gain as $A_{CM}$

We want this to be as small as possible, since this is how much the noise is amplified by.





Hence, our overall gain is $$\Delta v = A_{CM}v_{cm} + A_{DM}v_{d}$$
## Common Mode Rejection Ratio

$$CMRR= \frac{A_{DM}}{A_{CM}}$$
Where
- $A_{DM} = -g_{m}R_{D}$
- $A_{CM} = \frac{g_{m}R_{D}}{1+2g_{m}r_{o}}$

# Issues with DiffAmp

1. The tail current source is not ideal, hence, $A_{CM}\neq 0$
2. Mismatches in components
3. The presence of [[Noise in Analog Design]]

# [[Large Signal Modelling for MOSFET]]

The max allowed value of $V_{CM}$ for the MOS to be in saturation is $$V_{CM}<V_{DD}-I_{o}R_{D}+V_{tn}$$
The minimum value is $2V_{ov}+V_{tn}$

This is called the input common mode range 

Also remember that the small signal falls apart once the gate voltage at one side is so high that the all of the tail current goes through one side

# How to take the difference?

#comeback 
In the circuit, we have 2 outputs, but we only really have 1 output. What is the circuitry used to subtract?

One way to subtract the currents is by making a [[Current Mirror]] for the top MOS, and then taking the output from the side without the [[I2V Converter]] converter

![[Pasted image 20250912155423.png]]
$$\text{5T-OTA: 5 Transistor-Operational Transconductance Amplifier}$$
If we increase the gate voltage from the side with the I2V converter, ie, M1, the current increases, the current across M2 is decreased, but since the M4 is mirrored from M3, the current across it will be the increased current, which means the output will draw double the current difference.

This is how the inverting and non inverting terminals are defined

However, since the circuit is no longer symmetric, the common mode gain is no longer 0

Assuming a ideal current source, if we increase the common mode signal, the source voltage will increase, which means the overdrive will decrease.

However, we are dealing with MOS as current source. This means that the points in the [[I2V Converter]] are important, and the resistance of the current source is an important tuning knob

Remember that the output will be taken from the inverting side. Look at it from the POV of a [[MOSFET Amplifier]], the common source amplifier inverts the input.


# Analysing the [[Analog Frequency Response]]

For differential signals, since both the differentials are multiplied by the same [[Control System#Transfer Function|Transfer Function]] the number of poles is equal in each path

![[Pasted image 20250922190140.png]]

For differential signals, it's quite different, as seen in the above image


# Virtual Short?

- In DC analysis, the load MOS will have the same voltage
- In transient analysis, the load MOS will have opposite phase

