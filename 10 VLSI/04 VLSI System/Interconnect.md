Due to the small size and high frequency that the [[Digital Circuit]] work at, the interconnect starts acting like [[Power Lines]].



We see that the impulse [[Response]] of a lossless transmission line is $$V(l,t_{pd}) = V^{+}(l,t_{pd}) + V^{-}(l,t_{pd})$$
#caveat We are just using an impulse response, later on, we will perform [[Convolution]] to figure out the general response

Do understand that the [[Mathematical Modelling]] requires that certain boundary conditions have to be fulfilled so that the equation fits well.

To reconcile the boundary conditions, we need to add negative reflection $V^{\pm}$

We will make a coefficient $\Gamma_{L} = \frac{R_{L}-Z_{0}}{R_{L}+Z_{0}}$

$$V^{\pm} = \Gamma_{L} V^{+}(l,t_{pd})$$

At $t=2t_{pd}$, the forward and reflected wave reach $x=0$

To reconcile the wave and circuit equation, we have to add a forward wave $V^{+-+}$

After solving, we get $$V^{+-+} = \Gamma_{0}V^{+-}$$

Where $$\Gamma_{0} = \frac{R_{s} - Z_{0}}{R_{s} + Z_{0}}$$

This goes on forever; to end it we have to implement [[Matching]], ie, match the characteristic impedance with the source impedance

Eventually the voltage and current stabilise to some steady state value. To graphically show it, we use a bounce diagram.

We see that at every $t_{pd}$, we see a new reflection being generated

$$V = V^{+}[1+\Gamma_{L}\Gamma_{0} + (\Gamma_{L}\Gamma_{0})^{2}+\dots \Gamma_{L}(1+\Gamma_{L}\Gamma_{0} + (\Gamma_{L}\Gamma_{0})^{2}+\dots)]$$

#comeback Insert Bounce Diagram

If we analyse the system at $t=\infty$, we see that $V = \frac{R_{L}}{R_{S}+R_{L}}V_{s}$, which makes sense, as when everything is settled, the system is just a simple resistor bridge.

Do understand that the above condition holds tru for lossless lines! The decrease in amplitude is du to the reflection coefficients 
# Non-Linear Drivers

In [[Digital Circuit]], we deal with non linear [[MOSFET]] drivers.

To solve for this, we prefer using a graphical solution using the Bergeron Diagram.

To find the launch condition of the driver, we can find the point on the Driver equation where the slope is equal to $Z_{0}$ 

![[Pasted image 20260424065806.png]]

Now, for the first reflection, we plot the load equation and then shift the origin to the launch condition point. 

Now, from the launch point, we will draw a line that has slope = $-Z_{0}$. The intersection of that line and the load equation.

![[Pasted image 20260424065821.png]]

After infinite reflections, we see that the final output will be at 

# [[Capacitance]] in Transmission Line

Here, we are assuming the load is a capacitance. This causes us to solve [[Differential Equations]]

It's interesting to note that the differential equation here corresponds to a specific $\tau$ which corresponds to the [[RC Circuit]] behaviour of the transmission line and the external capacitance.

Furthermore, the charging only starts once the [[EMWave]] physically reaches the capacitor, which is associated with $t_{pd}$

$$V = V_{s}(1-e^{-\frac{(t-t_{pd})}{Z_{0}C}})$$

If we have incredibly fast [[Switch]], we see ringing even in the solution format.

# Lossy Transmission Lines

Once we include resistance, we encounter the following difficulties:
- The resistance ends up damping the amplitude of the signal as it passes through the interconnect
- A [[Phase]] gets added
- Ultimately, this requires us to consider the effects of frequency

For elemental section, we get

$$\frac{\partial V}{\partial x} = -R_{0}I -L_{0}\frac{\partial I}{\partial x}$$
$$\frac{\partial I}{\partial x} = - G_{0}V - C_{0}\frac{\partial V}{\partial x}$$

This comes out to be a pair of coupled [[Second Order Linear ODE]]

Solving this, we get 

$$V = V_{1}e^{\gamma x + j \omega t} + V_{2}e^{-\gamma x+j \omega t}$$

$$I = I_{1}e^{\gamma x+j \omega t} - I_{2}e^{-\gamma x+j\omega t}$$


If the Heaviside Distortion Free condition, ie, $\frac{G}{C} =\frac{R}{L}$, the phase velocity will be the same as a lossless line

$$v_{ph} = \frac{\omega}{\beta}$$

The characteristic impedance is now frequency dependent, meaning that we cannot match for all frequencies

$$Z_{0} = \frac{R+j\omega L}{G+j\omega C}$$

If the line's losses are kept to a minimum (ie, only taking the first order terms in $R_{0}, G_{0}$)

$$Z_{0} = \sqrt{ \frac{L_{0}}{C_{0}} }( 1+\frac{1}{2j\omega} (\frac{R_{0}}{L_{0}} - \frac{G_{0}}{C_{0}}) )$$

Now the issue is that we can only really control the inductance by inserting extra inductance.

If we increase [[Conductor]], then the leakage increases.

# Coupled Transmission Line

So far, the discussion has been focused on the signal path. However, the [[Ground]] path has a large role to play as well.

The main effect of the second line is the mutual inductance and mutual capacitance.

Think of this case, one line is rising and the other is falling. This essentially doubles the capacitance and any charging needs to be doubled.

#practical This is a more general form of [[CrossTalk]], as Cross talk refers to the capacitive coupling. However, in coupled transmission lines, we see that there is electromagnetic coupling as well.

We see that the [[Eigenvector]]s are $[1 \space 1], [1 \space -1]$

This essentially tells us that we should be interested in $V_{1}+V_{2}, V_{1}-V_{2}$ rather than just $V_{1}, V_{2}$

This is very similar to how we treat common mode and differential mode signals in [[Differential Amplifier]]. This tells us that those two signals have different paths, which when [[Principle of Superposition|superimposed]], give us the final output.

The two signals have different phase velocities, this is very important.

We typically only operate in one mode, since both modes have different final impedance. If we use both, only one will cease and the other will cause reflections

$$Z_{even} = \sqrt{ \frac{L_{0}+L_{M}}{C_{0}} }$$

$$Z_{odd} = \sqrt{ \frac{L_{0}-L_{M}}{C_{0}+2C_{M}} }$$

It's interesting to note that
1) The mutual inductance has opposite sign since the flux is linked in the opposite way
2) The mutual capacitance is only seen in odd mode as the voltage between the coupled lines is increasing twice as much, hence, why it's added twice
# Interconnect's Design Thinking

Given a process, I have the following parameters:

$$R = \frac{\rho L}{Wt_{m}}, C = \frac{\epsilon LW}{t_{i}}$$

When I look at the charge time, I see that (for a first order relation) when the length is fixed, the designer can only change the width. Unfortunately, the width has no effect on the charge time.

$$RC = AL^{2}$$

Now, let's look at the length. When we normalise the interconnect length and plot its frequency of appearance, I will notice two peaks:
- One corresponds to the local interconnect, which are device dependent 
- The second one corresponds to the global interconnect, which is die dependent

We see that there is no effect of scaling for the local interconnects. However, for the global interconnects, as we scale down, the global delay increases.

This is responsible for the stagnation in the clock speed. Nowadays, the clock speed is more or less stuck at $3.5GHz$

The solution is to divide the interconnect into shorter sections and use buffers to improve the slowing down effect.

We need to insert repeaters at regular intervals to help improve the behaviour of the line.

Let the segment wire delay by $AL'^2$ and the segment delay be $\tau$ 

We see that for $n$ segments, we will have the following delay

$\Delta = (n-1)\tau + \frac{AL^{2}}{n}$

We see that $n=\sqrt{ \frac{A}{\tau} }L$, when we take the derivative wrt $n$. With this, we end up doubling the delay instead of squaring.

#caveat Do keep in mind that we really shouldn't take the derivative wrt $n$, since it's a discrete valu

## Issues with Buffer

There are several issues with buffers:
- Buffers consume [[Power]] and silicon
- Typically, we do floor planning and [[Layout]] first, then put in the interconnects. However, it is quite possible that there is active circuitry beneath, making it so that there is no room to put in a buffer
- We either live with buffer insertion at non-optimal wire lengths or create space by pushing out existing cells/modifying the layout

One idea would be to have a bi-directional data transmission, however
- Global interconnects often include data buses
- However, putting a buffer fixes the direction of data flow
- Having a bi-directional transceiver means having the necessary control signals
- These control signals are generated from a control unit, which itself is located far away
 We only use unidirectional buffers

## Signal Integrity

As the interconnect wire separation is reduced, 
- There is serious signal integrity problem because of electrostatic coupling between the long wires
- Inter signal interference can lead to unpredictable delay variations
- Grounded shielded wired must often be inserted to avoid [[CrossTalk]]
	- This is called SGS (signal - [[Ground]] - signal)
- This leads to extra capacitance and extra loss

# Improving the Interconnect

## Current Mode Signalling

We can look at signalling using current rather than voltage. Current rise time is limited by [[Induction]] rather than [[Capacitance]]

In ICs, we can say that electromagnetic coupling is lower than electrostatic coupling.

Signal voltage swings are limited by scaled down supply voltages, however, this doesn't restrict current swings.

In fact, we could even use multiple current values to send more than one bit down the same wire

If we hold the voltage on the interconnect nearly constant, we see that

- dynamic power is negligible
- latency is much lower
- We also have the option to transmit multiple bits simultaneously
	- This improves both throughput and interconnect area

However, for this, we need to have almost 0 input impedance

Also, we end up using a [[Modelling Circuits#Lumped Circuit Model|lumped]] [[RC Circuit]], which acts like a low pass [[Filter]]. This means that this is ideal for low data rates.

To over come this, we could low swing current mode, which is better for higher data rates. However, static [[Power]] loss is higher

![[Pasted image 20260424071143.png]]

## Zero Input Impedance Circuit

![[Pasted image 20260424072959.png]]

This is a [[Current Source#Beta Multiplier|Beta Multiplier]] Circuit, essentially two [[Current Mirror]] 

Essentially, I get $r_{in} = \frac{1-\Gamma}{g_{mn_{1}}}$

Where $\Gamma = \frac{g_{mn_{2}}/g_{mn_{1}}}{g_{mp_{2}}/g_{mp_{1}}}$

This is a very robust parameter, since it's effectively PVT invariant

## Changing Filter Characteristics

We can make the interconnect (which acts as a low pass filter) have better high frequency response in the following ways
1) We can make the load inductive
2) We can provide additional drive during transitions (called Dynamic OverDrive)
3) We can put a capacitor in series with the input driver
	1) The RC in series acts like a high pass circuit

### Adding Inductance

![[Pasted image 20260424073247.png]]

We see enhancement of 500MHz in 3dB bandwidth 

The required [[Induction]] for significant enhancement is a few hundred of nano henries. To overcome this design requirement, we can reuse the beta multiplier from before and use it as a gyrator circuit
![[Pasted image 20260424073555.png]]
![[Pasted image 20260424073539.png]]

### Dynamic Over Driving

Here, we are essentially boosting the high frequency components by boosting the transition voltages

![[Pasted image 20260424073808.png]]

![[Pasted image 20260424073818.png]]

#### Comparing DOD and Inductance

- Dynamic over-driving improves throughput by 5 × over RC
- Inductive peaking does not offer substantial additional advantage when combined with dynamic over-driving.
- Inductive peaking shows throughput enhancement of 26% over RC


This leads to the following conclusions:
- For very high data rates, go with DOD.
- For low power and low data rate, go with inductive peaking, which gives improvement in both throughput and delay
- For low power and low data rate, one can combine both techniques, improving the performance by 20%

#### Improving DOD

![[Pasted image 20260424074200.png]]

We can use this circuit, which removes the [[Feedback]] [[Inverter]]

# Bidirectional Links

![[Pasted image 20260424074255.png]]

## Pre-Emphasis

#comeback 

# Variation Tolerant Current Mode

Here, we are aiming for PVT tolerance. In many short channel processes, the variations in transistor parameters are large, some parameters can vary as much as 60%.

We need to design circuits so that they are robust with respect to variations.

We will aim to have smart bias circuits, which will reduce mis[[Matching]] and need for large swing, which reduces power requirement. However, we need to ensure that the swing on the line is much more than the mismatch in the common mode voltages

PVT variations cause following issues:
1) Peak Current
2) Time that he strong drive is on
3) Line voltage swing
4) Operating point of [[Amplifier]]
5) 

