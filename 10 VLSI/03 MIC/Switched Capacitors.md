#Sources 
https://www.allaboutcircuits.com/technical-articles/an-introduction-to-switched-capacitor-circuits/
https://www.youtube.com/watch?v=WWwDGFx1Z08

#comeback 
https://www.youtube.com/playlist?list=PLq_MUr0hT_-lQB7WraF36sgt2Tjht28NL

# Functionality

These circuits work by using [[Capacitance]] in a very interesting way
- Using [[MOSFET]] as [[Switch]], we can control when and by how much the capacitor gets charged
- We can also control how often the capacitor gets charged via the frequency of the gate pulses. Using this, we can effectively use it as a resistance

Look at this [[OpAmp with Capacitors#Integrator|Integrator]] using only capacitors

![[Pasted image 20260320140447.png|756]]

$$R_{eq} = \frac{1}{fC_{1}}$$

Typically these circuits are used in open loop. These circuits are often used for crude purposes

The reason we have switches on the terminals of the capacitor is to prevent feedthrough 

# Handling Discrete Time

Using [[Laplace Transform#Heaviside Function|Heaviside Function]], we will explain how [[Nyquist Theorem|Sampling]] affects the [[Signals]] we are passing through the switched capacitor circuits.

Say we have an $x_{c}(t)$, which is a continuous time continuous valu signal. Now, we will take many samples of that signal, using two unit step functions that are right next to each other. 

We will define the signal $x_{s}(t)$ which is the sum of all of these sampled signals. We will take the [[Laplace Transform]] of this.

![[Pasted image 20260405000338.png]]

![[Pasted image 20260405000352.png]]


After taking the Laplace, we see that the spectrum of the sampled signal is an infinite sum of frequency shifted spectra.

As discussed in [[Sigma Delta ADC]], we often use the [[Z Transform]] for these cases, which can be converted using the [[Bilinear Transformation]]



# Implementing Circuits 

- Remember that [[Conservation]] of charge is only valid if [[Capacitance]] aren't being driven
	- Compare the MIC Quiz vs the [[Algorithmic AD Converters]]
![[Pasted image 20251119172516.png]]
![[WhatsApp Image 2025-11-19 at 17.24.25_8b2126d4.jpg]]

- Here, we look at the voltage transient, and equate the current

In the pipelined ADC, we see that the capacitors are isolated, hence, the charge is conserved.
# [[Noise in Analog Design]]

It's important to note that while resistors aren't being used, there is resistance in the form of switches. 

Each phase of the switched cap circuit will be adding noise.
# Charge Pump

This is a very important application of switched capacitors, often seen in [[Phase Locked Loop]]


## Four Stage Charge Pump
![[Pasted image 20260406033130.png|736]]

## Cross Coupled Charge Pump

![[Pasted image 20260320180134.png|612]]

This has the advantage of charging the load in both phases. Having two parallel circuits working means that one of the [[Capacitance]] is always charging in one cycle, and then that capacitor provides the charge for the second phase.


 

# Voltage Doubler

![[Pasted image 20260320173227.png]]

Using the charge balance equation, we can derive the value of the output voltage.

We see that as time goes on, the output voltage creeps closer to $2VDD$ 

We also see one of the core assumptions made while solving questions here is that the voltage across the capacitor doesn't change in steady state, which is being justified.

## Implementation

Let's see how we would implement each of the switches

1) S3 is the simplest, we just use an NMOS and feed it $VDD \rightarrow 0$ 
2) S2 is also simple, we just use a PMOS
	1) Make sure to feed it a different signal than the NMOS to avoid shoot-through
3) S1 is hard
	1) we can't use a PMOS directly, putting it in the same orientation as S2 means that when we are steady state, the [[landing page#Parasitics|body diode]] will cause the current to flow from 2VDD to VDD
	2) If we flip the PMOS so that the diode faces the right way, we need to provide HIGH voltage that is greater than the output of the voltage doubler
	3) Hence, it makes the most sense to use an NMOS
	4) Ensure that the GATE voltage is kept on the lower side, as a high enough voltage can cause the [[Dielectrics]] to breakdown
4) S4 has a clearly defined diode direction
	1) Using a PMOS means that we can give the gate $V_{out}$ voltage, making the circuit much easier

## Design Considerations

We have the following design considerations while making a voltage doubler
- Switching Frequency 
- Output capacitor
- Switching Resistance

# [[Mathematical Modelling]] 

Often when we model the SCC, we operate it in no load condition.

However, we need to model it in load conditions as well.

To model it, we often show the SCC as a [[Transformer]] (we are operating in DC condition, not [[AC]], transformer is just chosen as it is a linear element that scales voltages)

The SCC has output resistance of $R_{o}$, which is composed of

$$R_{o} = \sqrt{ R_{SSL}^{2}+ R_{FSL}^2 }$$


Onto the components:
- $R_{SSL}$
	- $R_{SSL}$ models the charge sharing loss
	- It is inversely proportional to the switching frequency
	- This is the asymptotic loss at very low switching frequency
	- This loss is independent of the $R_{on-switch}$ loss
	- The assumption is that the switch is on for sufficiently long time, allowing the charge to fully redistribute, hence why it matters more at lower frequencies
- $R_{FSL}$
	- This models the resistive losses due to conduction losses.
	- This is the asymptotic limit at infinite frequency
	- This matters more at higher frequencies

## Method for Calculation

We will look at voltage doubler circuit

### RSSL

For $R_{SSL}$,

- We need to find the output charge throughout the whole system, ie, the charge in the first phase and the charge in the second phase
- Prepare the normalised charge flow [[Vector]] for all the intermediate (flying) capacitors 

The Vector would look like

$$\alpha_{C}^{\phi_{i}} = [\frac{Q_{c_{1}}^{\phi_{i}}}{Q_{out}},\frac{Q_{c_{2}}^{\phi_{2}}}{Q_{out}} \dots]$$

Basically, we make the vector for each phase, and each entry in the vector represents a specific capacitor's normalised charge for that period

$$R_{SSL} = \Sigma_{i=1}^{n} \Sigma_{j=1}^{k} \frac{(a^{j}_{{c,i}})^{2}}{2C_{i}f_{sw}}$$

- n is the number of flying capacitors (Output capacitor is not part of this)
- k is the number of phases
### RFSL

For RFSL, we will also make the normalised charge vectors for all switches

$$\alpha_{r}^{\phi_{i}} = [\frac{Q_{c_{1}}^{\phi_{1}}}{Q_{out}},\frac{Q_{c_{2}}^{\phi_{2}}}{Q_{out}} \dots]$$

Basically, we make the vector for each phase, and each entry in the vector represents the amount of charge that flows through a switch

$$R_{FSL} = k\Sigma_{i=1}^{n} \Sigma_{j=1}^{k}R_{i}(\alpha_{r,i}^{j})^{2}$$

# Application

Because of the output resistance' design limitations, the switched capacitor circuits are mainly used in low power applications