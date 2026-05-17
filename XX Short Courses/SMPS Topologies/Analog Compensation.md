This is covering [[Analog Frequency Response]]

Here, we are talking about [[Stability]] compensation in [[Analog Design]], specifically for [[DC-DC Converter]]

Typically, we use negative [[Feedback]] to ensure the output follows the reference value

To measure the stability, we use [[Bode Plot]] to understand how the system works.

We require compensation to adjust for the poor phase margin performance, especially when using the [[RLC Circuit]]

# Crossover frequency 

Du to the discontinuous nature of the SMPS, the [[Control System#Transfer Function|Transfer Function]] includes delays and zero order hold characteristics

- The delay will be modelled as $e^{-st_{\text{delay}}}$
- The zero order hold will be modelled as a time delay, using $e^{-\frac{s}{2f_{sw}}}$


# Types of Compensators

- Type I
	- Here, there is a [[Singularity|Pole]] at origin
	- No phase boost
	- This is used when the power stage phase shift is small
	- This leads to a large overshoot in the presence of a load change, and there, implemented with fast overvoltage protection
- Type II
	- Here, there is a pole at origin, and a pole and a zero
	- Up to $90 \degree$ [[Phase]] boost
- Type III
	- Here, there is a pole at origin, 2 poles and 2 zeroes
	- Up to $180 \degree$ phase boost

## Type I Compensator

This can be implemented by a [[OpAmp with Capacitors#Integrator|Integrator]], ie, just put a capacitor in negative [[Feedback]] of the [[OpAmp]] 

When talking about [[Buck Converter IC]], we could see up to $90 \degree$ phase margin if the gain crossover frequency is much smaller than the poles



#caveat Ensure that the quality factor is low, if it's too much than it will create a notch, causing instability. This is where the gain margin of the system will play a role, the gain margin needs to more than 10dB, else, oscillations will start

### What happens after we put the capacitor

When we put the capacitor across an opamp, the transfer function changes from $A_{o} \beta$ to $\frac{-1}{RCs}$

It's very interesting to note that 
- There's a negative sign being introduced
- Both the opamp's gain and the resistor bridge are nullified by the compensation
- The resistor bridge's bottom resistor appears in the DC point of view but doesn't come in the small signal model

### What happens if we use an OTA

If we use an [[Differential Amplifier]] as our error [[Amplifier]], we see that
- The capacitor will be at the OTA's output
- This time, the resistor bridge will be in the transfer function

The transfer function is $\frac{\beta g_{m}}{sC}$
## Type II Compensator

This can be implemented using an [[Optocoupler]]

I would like to use type II compensation to shift the $\omega_{ugb}$ more to the left. However, as seen from [[Snap your fingers]], we would like to have a slope of $-20dB/dec$ before we hit $\omega_{ugb}$. This can be implemented by adding a parallel branch using a capacitor and resistor.

This is not possible with just the type II compensator, unless if we have an additional zero. In a DC-DC converter, this is implemented using the ESR zero.

However, since this always have a net negative phase, it cannot be used for voltage control mode CCM.

## Type III Compensation

We will implement this by add an [[RC Circuit]] branch in parallel to the first resistor in the resistor bridge

We would want the order of the pole-zeros to be

$$\omega_{p_{0}} \rightarrow \omega_{z_{1}} \rightarrow \omega_{o}\rightarrow \omega_{z_{2}} \rightarrow \omega_{ugb} \rightarrow \omega_{p_{1}} \rightarrow \omega_{p_{2}} $$

### Designing Type 3 Compensator

#Sources 
https://www.youtube.com/watch?v=5Z-Ymmz9gqo
https://www.onsemi.com/pub/collateral/and8143-d.pdf

Essentially, we are making a double zero before the LC pole and a double pole after the LC pole

![[Pasted image 20260308184212.png]]

# Digital Implementation
## Bilinear Transformation

Here, we are using the [[Bilinear Transformation]] for implement the type 2 compensator

This is because this transfer function is easy to implement on an [[Embedded System]]

## System

The system will consist of 3 parts:
- Compensator
- Modulator
- Plant

### Modulator

This is responsible for creating the [[Pulse Width Modulation]].

Here, we amplify the error using an [[OpAmp]], before feeding it to a pulse generating circuit, which is measured using an [[Successive Approximation ADC]] and [[Interrupt]]

## VCM vs PCCM


| VCM (Voltage Control Mode)                  | PCCM (Pseudo Continuous Control Mode)           |
| ------------------------------------------- | ----------------------------------------------- |
| Low [[Noise]] sensitivity                   | Higher noise sensitivity                        |
| Lower cost                                  | Higher cost                                     |
| Resolution is limited by a PWM timer        | Resolution is limited by [[Comparator]] latency |
| Type III feedback design                    | Type II feedback                                |
| Relatively slow [[Response]] to I/O changes | Requires slope compensation to reject harmonics |
| Less complex                                | More complex                                    |
| Requires additional current protection      |                                                 |

# VCM Implementation on Controller

#comeback Insert diagram and understanding

