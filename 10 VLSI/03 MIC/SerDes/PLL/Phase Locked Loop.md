When talking about [[Serial Deserialiser]], the first circuit that comes to mind is PLL

![[Pasted image 20251112174217.png]]
## Mathematical Overview

The [[Control System#Transfer Function|Transfer Function]] is

$$\frac{\phi_{VCO}}{\phi_{in}} = \frac{(K_{PD}\times K_{VCO})}{s+\frac{s^2}{\omega_{LPF}}+(K_{PD}\times K_{VCO})}$$

Where
- $K_{PD}$ is the gain of the phase detector
- $K_{VCO}$ is the gain of the VCO

# Function

PLL is a [[Control System]] using a [[Voltage Controlled Oscillator]] and low pass [[Filter]], which has [[Feedback]]

Basically, we want to implement the following control: 

$$\omega=\omega_{0} + KV_{{cont}}$$
## How it works

Say I have 2 sin waves, Ain, and Aout

If I want to subtract the [[Phase]], I can multiply them and use [[Trig Identities]]

This presents me 3 cases:
1. They are perfectly matched
	1. In this case, I get $\frac{Ain \times Aout}{2}(\sin(2\omega t) + \sin(0))$
2. They have different frequencies, say $\omega, \omega-\Delta \omega$
	1. In this case, I get $\frac{Ain \times Aout}{2}(\sin((2\omega - \Delta \omega) t) + \sin(\Delta \omega t))$
3. They have the same frequency, but different phases
	1. In this case, I get $\frac{Ain \times Aout}{2}(\sin(2\omega t + \phi_{in} + \phi_{out}) + \sin(\phi_{er}))$

This is why we have a low pass [[Filter]], it will remove the sin wave that has higher frequency, allowing us to focus on the error term. 

In locked state, the error term will provide DC output

We will define the gain of the PD as $\frac{dV_{e}}{d\phi_{e}}$

Now onto the VCO. 

In time domain, we get $\Delta \phi_{{out}} = K_{{VCO}}\int \Delta V_{C} dt$

Using [[Laplace Transform]], we get $$\frac{\phi}{V}= \frac{K_{VCO}}{s}$$






## Steady State Operation

At steady state, there will be non-zero phase difference. However, the frequencies are the same

#application 
This is used in [[Digital Circuit]] to generate various clock frequencies from just one [[Piezoelectric Effect]] oscillator

We use [[Clock Frequency Divider]] and feed it into a SerDes

![[Pasted image 20251106163838.png]]

There are many design considerations, like

- The low pass filter needs to be [[Frequency Response#Analysis Using Coefficients|critically damped]]
- There needs to be proper consideration of the time constants



# Conditions for locking

- The VCO must be able to hit the input frequency, else, locking won't occur

# Phase Frequency Detector

The following [[FSM]] is useful to engage locking

![[Pasted image 20251112175429.png]]

These UP and DOWN pulses will control a control source.

![[Pasted image 20251112180107.png]]

The reason we are using a charge pump here instead of an RC filter is

1. It won't be able to pull the spikes quickly enough
2. The phase difference that it adds is frequency dependent, which means that it is hard to predict if/when the locking will occur

Compare this to the charge pump

1. It has infinite gain with respect to phase, acting like a [[Comparator]]
2. When phase locking occurs, we see that the two control inputs will just be spikes and the input voltage to the VCO will be constant

When implementing the charge pump, we implement the current source as a [[I2V Converter|cascode]]. Now, what happens is that to turn off the current source, we change the bias from the necessary bias to the OFF condition

Implementing a cascode lets me improve the quality of the current source.

