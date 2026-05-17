Sensor measures the valu of the process output that we wish to control, the valu we are measuring is called the Process Variable

A sensor is a device that has a characteristic that changes in a predictable way when exposed to the stimulus it was a designed to detect. 

It doesn't actually detect the process variable, it measures the [[Response]] to the changes in the process variable.

# Transducer

A transducer is a device that converts one form of energy into another. The output of a sensor may be a mechanical movement/change in position.

Transducers are used to convert the output of a sensor into a standard [[Signals]] that a [[Controller]] can use.

Transducers can be in both the input and output side.

# Standard Instrumentation [[Signals]]

1) Pneumatic (using air for signal transmission)

We commonly use 3 to 15 psig,

psig = absolute pressure - atmospheric pressure

Most commonly, an I/P transducer is used. This converts a 4-20 mA signal into a pressure signal (P). 



This conversion process is normally linear

#elab 

The reason that the conversion process is linear is to improve latency. Yes, accuracy suffers, but a faster conversion is preferred in instrumentation




2) Current Loop

Current loop lies between 4-20mA, generally for the output, we use the full 4-20mA range.


Current's major advantage is its long distance communication, ie, if we used voltage, there would be a drop (the reverse of [[Power Transmission]] due to the fact that th), ie, they are [[Noise]]-immune

#elab 

We prefer to not use 0mA in the range as it doesn't let us differentiate between an actual 0 and a dead 0 (ie, when the [[System]] is not working)

Disadvantages include 

- Only 1 transmitter per current loop

#elab 
Think of a system where we are measuring the pressure, temperature and velocity of a system

If they are connected in the same system, then we see that for different values of the process variables, we see 

- No supply/output isolation
- Increase in load resistance will lower the supply voltage to the transmitter producing the signal

3) 0 to 10 volt

Not commonly used in many [[Control System]] due to its susceptibility to induced noise+ distance of instrument  + final control element is limited due to voltage drop

# Instrument Properties

## Range

The range of a sensor is the lowest and highest value it can measure within its specification

## Span

Span of a sensor is the high end of the range minus the low end of the range

## Resolution

It is the smallest amount of input signal change that the instrument can detect reliably

$$resolution = \frac{full \space scale}{2^{n}-1}$$
## Accuracy

Accuracy of a measurement describes how close the measurement approaches the tru valu of the process variable.

It is often expressed as a % error over a range or an absolute error over a range.

#caveat 
This is a characteristic of the instrument, not of the environment (ideally).
## Precision

Precision refers to the stability of the sensor readings. Drift is analogous to accuracy and error.

This refers to how reproducible the results are, ie, how close repeated measurements are

![[Pasted image 20250108154400.png|500]]

A precise reading is reproducible, ie, it gives less standard deviation about the [[Expectation]]
## Drift

Drift occurs for 3 main reasons

 - Contamination
 - Stress developed in the instrument du to operation


There are three types of drift

- Zero Drift
Here, the whole calibration shifts due to slippage, permanent set or lack of warming up time

- Span Drift
It is the proportional change in the indication along the upward scale. Here, the slope of the input/output relation ch

- Zone Drift
If the drift occurs only over a certain zone of the span, zone drift is said to occur

Drift can be rectified by regular calibration under standard conditions

# Instrument Gain

Instrument gain is often called as sensitivity. The sensitivity of a sensor is the ratio of output signal to the change in process variable, akin to [[OpAmp with Capacitors#Transfer Function|Transfer Function]]

Example: for a thermocouple, sensitivity is 5mV/C

## Sensitivity

Sensitivity refers to the slope of the input-output calibration curve. IE, the smallest change in the input to which the instrument responds.

Sensitivity can be increased by increasing the slope, but this might adversely affects the precision.

## Hysteresis

Also called dead zone, dead space

This refers to the maximum valu that the instrument cannot respond.

This is also seen in [[Logic Gates]] where there isn't a sharp sharp voltage when the value changes.

Hysteresis can be used to our advantage, ie, making the instrument more resistant to changes in the environment.
## Dead Time

The dead time of an instrument is the time it takes for an instrument to start reacting to process change

Also called latency

# Order of Instrument

Refers to the input/output relation of the instrument, using [[Differential Equations#Order|order]] [[Frequency Response#Laplace of a System|of a system]]

A 0 order instrument is just a linear relation

A 1st order instrument is exponential relation.

Extra orders contribute to extra delay, but also more safety

# Issues
#application 

- What are we trying to control? 
- Does the sensor make sense for the task at hand?
- Is it properly placed

## Maintenance

There are 3 types of maintenance

- Reactive maintenance
This is best for non critical processes, ie, the process can be halted without adversely affecting the whole process.

- Proactive maintenance
For mission critical processes (like nuclear), the maintenance will occur regardless if issues are present or not

- Predictive Maintenance
Here, we take measurements to make sure that they lie in a predetermined band of values, even using [[Machine Learning]]


**The type of maintenance we us depends on the process, not the instrument we end up using**

This leads us to reliability engineering, ie, maximising the reliability or [[probability]] that an automation device will perform its intended function over a specific time period under clearly understood conditions

# How to check for faulty instruments?

Considering one fault at a time in the system, go through the following steps

- If a fault has been detected, cross reference the faulty valu and the valu shown using the unitary method
- Check the two values  
- Make sure that we have at least 1 ground truth so that we can cross reference

Also called Piping and [[Instrumentation]] Diagram, piping refers to how the process variable flows.

Pictures can be used to represent processes, however, it is not practical for multi-loop processes.

We prefer to use abstract representations, using tags (a combination of letters and numbers) to identify the type and function of the instrument.

Tag Description follows in the following format

$$\underbrace{X}_{\text{first letter indicates the measured variable}} \underbrace{YZ}_{\text{proceedng letters show the operation type}}$$

Numbers below XYZ tell us about the process loop the system is in

Table for X:
- [[Temperature]]
- Pressure
- [[Flow]]
- [[Level]]
- Y-converter

Table for YZ

- R-recorder
- I-indicator
- T-transmitter

The line is very important

- No Line means that the instrument is mounted in the field, near the process
- Solid Line means that it is mounted in the control room, ie, accessible to the operator
- Dotted line means that the instrument isn't directly accessible

The shape is also very important

- A circle is a distinct element
- A circle inside a square means that it has shared display, ie, modes of operation
- A hexagon means computer logic function (SCADA). This generates history as well as indication 
- A diamond in a square means a programmable logic control (DISCADA)

![[Pasted image 20250115103343.png]]

## Plc vs computer
#elab 
Plc is strictly hardware, sequential, good for small I/O

If maintenance is an issu, go with computer

# Piping
![[Pasted image 20250115103548.png]]

#elab 
Based on the shape of the instrument, we can figure out if we are sending current or voltage [[Signals]]


# How to select a loop

Generally, different input/output get different loop numbers.

Furthermore, proximity to other instruments gets the same loop. This means that if an instrument is located far away, it will get a different loop number.

# Process Flow Diagram

This is a highly abstract representation of a process, where only the process is described, not the specifics, like of control type, proximity or type of signal passed.

This describes the process and efficiency of the process, while the P&I diagram is useful for the instruments' maintenance.

# How to pick sensor?

- Analyse if we want spot or continuous?
- What are properties of the process variable?
- What are the conditions of the process?