#application #practical #elab 

#Sources https://www.allaboutcircuits.com/technical-articles/introduction-to-analog-ic-design/

![[Pasted image 20250514110713.jpg]]

In analog design, you will encounter the following issues. Design depends on the following parameters

- [[Noise]]
- Gain
- [[Power]]
- [[AC#Reactance|Impedance]]
- Supply Voltage
- Voltage Swing
- Speed
- [[Linear System|linearity]]
	- This is quantified by [[Rectifier#Total Harmonic Distortion|THD]] 

# Bias

To make sure the [[Signals]] can be appropriately handled using analog design, we need to shift the signal so that it can be used in the circuit's region of operation.

This means that we need to be able to handle both large and small signal modelling

# I/O Impedance

## Voltage Source

Here, let's take a simple case, a voltage, a series resistance and the load resistance. 

Ideally, we want $R_{S} \rightarrow 0$

## Current Source

Here, we will have a current source, a parallel resistance and the load resistance.

Ideally, we want $R_{P}\rightarrow\infty$

## Calculating Input Impedance

This is the impedance seen from the input side, or in other words, if a test voltage is applied from the input side, how much current flows.

This allows us to find out what the input impedance is

## Calculating Output Impedance

This is the impedance seen from the output side when a test voltage is applied after all the other sources' effects are removed.

Basically, how much current flows from the output side to the rest of the circuit when voltage is applied from the output side.

### Appreciating Output Impedance
![[Pasted image 20250906121644.png]]

This applies a lot to 

## Blackman's Theorem

This is useful for making the [[Basics of Solving Circuits#Thevinin's Theorem|thevenin equivalent]] for the [[Amplifier]]s with [[Feedback]]

$$R_{out} = R_{out}^{A\lim0} \frac{1+R_{short}}{1+R_{open}}$$
- $R_{short}$ is the return ratio when the amplifier is short
- $R_{open}$ is the return ratio when the amplifier is open

# Voltage Swing
## Input Swing

This refers to the [[AC]] input swing that the input [[Signals]] will have, ie, the peak to peak voltage that the input has.

# Supply Voltage
#comeback Why can't we have low supply voltage


# [[Singularity|Pole]] by Inspection

We can estimate that each node in the signal path contributes a pole.

To calculate the node, disconnect all independent sources and find the following
- The resistance from the node to AC Ground
- The [[Capacitance]] from the node to [[AC]] ground

## Zero By Inspection

To estimate a zero, look for parallel paths. 

A zero by definition causes the output to become zero.

The parallel path can be intuitively thought of as the current coming through the node ends up becoming 0.
## Finding [[Singularity|Poles]]

#Sources https://www.youtube.com/watch?v=6VUJCUhk-Bg

- Poles only depend on the topology, it doesn't matter where we are taking the input\output
- A good rule of thumb is that the number of poles is equal to the number of [[Induction]] or [[Capacitance]]


# Slew Rate vs Bandwidth

- SR refers to the large signal characteristics
- While GBW handles the settling characteristics of small signals

