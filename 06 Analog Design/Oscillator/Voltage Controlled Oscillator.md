These [[Oscillator]] are made using [[MOSFET]]

Essentially, we are able to change the operating frequency by changing the control voltage. This is often used alongside a [[DC-DC Converter]], like a buck or boost converter

I want to achieve the following control $$\omega=\omega_{0} + KV_{{cont}}$$

# VCO-Ring Oscillator

Here, all the PMOS are operating in deep triode region, ie, $VSG\gg VSD$


# Starved Ring Oscillator
![[Pasted image 20260402105637.png]]


A common digital VCO is a using a starved [[Inverter]], basically an inverter which is fed from a controllable current source


Basically, by controlling the strength of the source and sink current sources, we can vary the oscillations.

https://www.researchgate.net/publication/308323142_Design_of_a_Linear_and_Wide_Range_Current_Starved_Voltage_Controlled_Oscillator_for_PLL

## What region should the starvers be in?

1) If I want tunability over a large range, I will want them to be in triode
2) If I want [[Linear System|linearity]] and voltage source [[Noise]] suppression, I will go for saturation 
# Phase [[Noise]]

This is a figure of merit for VCOs

The imperfect [[Dirac Delta Function]] causes changes in the input [[Signals]], causing changes in the instantaneous frequency, but they can cause distortion to the signal.





