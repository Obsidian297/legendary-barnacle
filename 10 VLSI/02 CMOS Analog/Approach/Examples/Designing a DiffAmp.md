Here, we are designing a [[Differential Amplifier]], specifically, the 5T-OTA
![[Pasted image 20250918172719.png]]
Here are the parameters we are interested in from the [[Analog Design]] perspective:

- [[Power]]
	- This is an easy requirement, since there is only one current source
- CMRR
- Power Supply Rejection Ratio
	- This refers to the [[Noise]] from the power supply
- Gain
- Input Common Mode Range 
	- This refers to the voltage between which our output can swing so that all of the [[MOSFET]] remain in saturation
	- For the given case, our range is $V_{Ov_{mirror}}+V_{th_{1}}+V_{Ov_{1}}\rightarrow V_{DD}+V_{Th_{1}}-V_{SG_{3}}$
- [[Analog Frequency Response]]
	- We will look at the GBW
- [[01 Electrical Engineering/06 Analog Design/OpAmp/OpAmp#Slew Rate|Slew Rate]]
	- The interesting thing is that the same capacitance plays a role in the GBW as well as the slew rate

If there is bias instability, the source terminal will increase to compensate
![[Pasted image 20250918173433.png]]
![[Pasted image 20250918170953.png]]

To analyse, our first question should be what is the input, which are
- $V_{CM} = \frac{V_{in_{1}}+V_{in_{2}}}{2}$
- $V_{DM}=V_{in_{1}}-V_{in_{2}}$

# Question
![[Pasted image 20250918172622.png]]

We are tackling the parameters in the following order:
- $A_{V}$
- $A_{CM}$
- $\omega_{3dB}$
- SL

First, we approached the gain

Here, we took a long look at the [[Small Signal Analysis for Diode]]

$$i = g_{m}v_{{gs}}+g_{{ds}}v_{ds}$$
![[Pasted image 20250918175423.png]]
- Now, there was a bold assumption, the gate voltage at M4 is constant
- This was justified after looking at the small signal current
	- $g_{m} \gg g_{ds}$ 
		- This tells us that a small change in the Gate voltage leads to a large change in current or have a large change in the drain current
		- Which means that for  M4, the drain voltage would have a large change

Now, we looked at the common mode analysis

- Here, the voltage at the current source terminal will be some finite voltage, not [[AC]] ground as treated before
- The current in both sides will increase
- Now, making the small signal model, we see that the situation reduces to a common source [[MOSFET Amplifier]] 

Our CMRR comes out to be $2g_{m}(r_{0_{2}}\parallel r_{0_{4}})(1+2g_{m}R_{SS})$

This tells us that if we increase our $R_{SS}$, ie, improve the current source' behaviour our CMRR increases, which means better performance.


Now, if we look at the given requirement, we see that the rule of thumb of $V_{ov}$ is no longer valid, our ICMR won't come properly