After looking at the [[Basics of OpAmp Design]], we need to understand which parameters need to be considered depending on the application.

# Single ended vs Differential

- Output swing is more in single ended
- There is a mirror pole in the 5T-[[Differential Amplifier]]
- In differential, we need another bias voltage
	- This bias voltage can cause [[Instrumentation#Drift|drift]] because it need not be equal to $\frac{ISS}{2}$
	- To overcome this, we can use [[Feedback]] in a particular way: CMFB
		- Here, we use a [[Comparator]] to sense the voltage changes, and then the output adjusts the voltages so that the current through the load is the same as the branch current

# Comparison of Each Topology

![[Pasted image 20251118173510.png]]

Two stage gives the best slew rate
## Approach for Comparison

Given different [[Analog Design]], we will use the following analysis tech

- Check if the [[MOSFET]] are p-type or n-type
- Check how much current will be flowing through that node
- Check the [[OpAmp Design Considerations#Comparison of Each Topology|topology]]
- Use [[Small Signal Modelling for MOSFET]]
- Speed is dependent on the $gm$ of the circuit

This helps us choose the best topology for the #application 

## Common applications

- High speed receiver
	- We want high speed
	- We are fine with lower gain in this case
		- We can amplify later on
- Precision Low Frequency Sensor
	- We are fine with lower speed
	- However, high gain and swing are absolutely mandatory
		- In fact, we'd want rail to rail swing here
- [[Switched Capacitors]] [[ADC]] Driver
	- Slew rate and speed are highly necessary 

## Improving swing

To improve the swing, we can use a class AB output buffer, ie, a push pull stage

Basically, we treat it like an [[Inverter]]. The inputs will be from the previous stage of the two stage, but passed through a common drain, shifting the DC value, before going to the push-pull's gates.

# Telescopic OpAmp

Here, we are taking a [[Differential Amplifier]] and adding [[I2V Converter|cascode stage]] to it

![[Pasted image 20251120231250.png]]

Some general observations
- This has much lower swing than the OTA as the cascode transistors eat up headroom
- The [[Feedback in Analog Design]] is the same as the OTA (pole is at $\frac{gm}{C_{L}}$)
- There are 6 poles in the [[Control System#Transfer Function|transfer function]]



# Folded [[Differential Amplifier]]

This is a configuration where we have the same gain, but much better swing.

The disadvantage of using a folded cascode over the other structures is that we have an additional current source, ie, another [[MOSFET]] that we will need to bias
![[WhatsApp Image 2025-11-11 at 18.21.51_d8168231.jpg]]

Here, the current source is implemented using many transistors because

- Gain depends on the output impedance
- Each current source takes at least a transistor to implement
- The output impedance has a branching path, which means that both the above and below path need to have similar impedance

# ICMR

Refer to [[Tarun's AMA]]


