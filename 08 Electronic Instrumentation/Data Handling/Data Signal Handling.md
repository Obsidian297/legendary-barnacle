This refers to the digital processing the [[Signals]], especially to those we receive in [[Instrumentation]]

The sensor/transducer is a medium to convert a signal from one form to another

The signal conditioning involves the manipulation of the transducer's raw output into a form suitable for A/D conversion.

# [[ADC]]

This takes input from the signal conditioning unit, and converts it into [[Bits]]

The choice of ADC depends of the type of sensor/transducer that is used

The following characteristics are key when choosing the ADC

- The dynamicity of the range
- Impedance
- Signal Frequency


## Dynamic Range

This is the span of the input corresponding to the detectable output. It is the ratio of the maximum full-scale output signal to the lowest meaningful output signal.

Two questions are important 

- What sensor should be used in this application
- What process conditions and control conditions are relevant for the operation

Many types of ADC exist, here are the most common types

- Successive Approximation Converters
- Integrating Converters
- Flash (Parallel) Converter

Increasing the resolution results in either higher cost and/or lower conversion speed



# Handling Multiple Inputs

#caveat 
There will be separate [[Amplifier]] for each inputs unless you use this set up

First, the [[Signals]] will be conditioned, ie, running through [[Filter]]

Here, I can use a [[MUX]] to handle multiple inputs. 

Then, after passing through the MUX, it'll be amplified and then will be ran through the signal processor.

# [[Amplifier]]

The amplitude of analog input signals can vary over a very wide range.

Preferred range is 1 to 10 volts, since ADCs perform the best

We can use fixed gain amplifiers, which increase the [[Instrumentation#Sensitivity|sensitivity]], but doesn't increase the dynamic range.

We will prefer programmable gain amplifier, as they are easier to reconfigure. They can easily change the dynamic range as the gain can be changed.

Using variable gain, we can effectively increase the [[Bits]] that our ADC outputs

If we are adding a gain of 100, that's effectively adding 6 bits to the number of bits.

This changes the resolution of the system

The common mode rejection characteristics of this type of amplifier can attenuate the effects of [[Ground]], noise and other error sources

## Single Ended

Single ended inputs all share a common return or ground line. The low ends of the signals return to the amplifier through the system ground connections, ie, both are referenced to the ground

## Differential signal
A differential arrangement allows the inputs of the amplifier to make direct connections to both ends of the actual signal source.

It is desired to use when the signal level is small and a significant
difference in ground potential.

## Isolator

If cost is not a limitation, isolator offers the highest performance under all conditions.

Injecting isolator into the signal path interrupts all direct path.

# [[Filter]]

We can use [[RC Filter]], even to handle differential inputs. We need to ensure that the top and bottom paths have same values

# Input Buffering

The input characteristics of most data acquisition board are suitable for general applications. In some cases, the input resistance is too low. Some [[Instrumentation#Transducer|transducers]], especially those that use [[Piezoelectric Effect]], have very high output impedance. Direct connection to data acquisition system can cause errors.

To solve this, [[Feedback#Buffer|buffers]] can be employed.

# Current Conversion

The need to measure signals in the form of currents is quite common in data acquisition systems.

The output from remote transducers are often converted using two-wire transmitter. 

At the data acquisition system, current is converted back into voltage. Using a $250\ohm$ resistor can be used to convert $4-20mA$ 

Generally speaking, the largest resistor decides the maximum resolution. Stability of the resistor is necessary to avoid [[Noise]] 

Higher resistance leads to increased [[Power]] losses.

The DAC cards will need $10nA$ to operate. It is hard to distinguish between the power losses.

The solution is to use a precision [[MOSFET]], which minimises the bias current.

The resistor in both methods is the same. 

However, the transistor has the following advantages

- Input impedance is high of transistor
- The transistor can supply the DAC's driving current















