#Sources https://www.onsemi.com/download/application-notes/pdf/and8311-d.pdf

This is a modified [[LC Oscillator]]. Essentially, it makes a resistance divider using [[Complex Number]]

![[Pasted image 20260207104004.png]]

- We can put a [[Transformer]] to ensure galvanic isolation
	- This also lets us change the output voltage more easily
- Now, we can use a DC supply and [[MOSFET]] [[Switch]] to generate an AC supply, which we will pass through the transformer, which will then be passed through the transformer, which will be in centre tapped [[Rectifier]] configuration, converting it to DC

![[Pasted image 20260207104757.png]]

- Now, depending on the frequency, the system can act as a [[DC-DC Converter|Buck or Boost converter]]. If the switching frequency is higher than the resonant frequency, it will be a buck converter
- [[Buck Converter IC|Dead Time]] is a massive concern.
- If the circuit is [[Induction]] dominated, the switching will be done at the Zero Voltage Switching (ZVS mode). This eliminates [[Capacitance]] losses 
- The reason we don't operate this above resonant frequency is because then, the peak current will be quite high, and the switching will occur at the switching time, causing high losses
	- Another reason is that if we are using the LLC as a buck converter, we don't need to provide galvanic isolation due to the lower voltage

# Hybrid Flyback

This is a [[Basics of SMPS#Flyback Converter|Flyback Converter]] merged with an LLC

- Here, there is a charge phase, causing the reactive elements to charge up
- Then, there is a transfer phase, where the accumulated energy in the reactive elements flows to the output
- The advantage of this topology is that due to the capacitance storing energy instead of the transformer, we transfer the same energy using a smaller transformer
- The difficulty in designing this 
	- That we have to match the timings of two [[Signals]]
		- The magnetising current, which is defined by the peak current and output voltage
		- The current through the leakage inductance and resonant capacitor
	- These two currents need to match with the switching speed
	- When dealing with the components, we can only change the resonant capacitor value, fixing the output voltage
	- To allow multiple output voltages from the same system, we can do [[Switch#High Side vs Low Side|Low Side Switching]], through which we do Zero Voltage Switching, meaning that we can have the same system configured for two different voltages just by switching the bottom transistor again
		- This happens because we are using the [[Modelling MOS' Capacitances|Parasitic Capacitance]] of the transistor, allowing us to change the capacitance during the off time