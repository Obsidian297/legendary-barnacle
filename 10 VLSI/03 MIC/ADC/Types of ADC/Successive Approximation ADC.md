
This is the most popular [[ADC]] for general applications. It is relatively low cost and simple to construct, as it just has a single [[Comparator]]
![[Pasted image 20250420035357.png]]

Think of this as a physical implementation of [[Binary Search]]
![[Pasted image 20250911154206.png]]

- Control signals are generated using an [[FSM]]
- Conversion is made one bit at a time
- The [[DAC]] output is compared with the analog input

Generally, the capacitive DAC is used, since it is power-efficient, however, there is no restriction on the DAC

Further notes

- SAR-ADC are fairly fast, they produce their output in around N clock cycle
- They are limited by the switching speed, ie, how long it takes to go from $0\rightarrow 1$, settling time of the DAC, the comparator's speed
- They require [[Sample and Hold Circuit]] for fast charging, but we also want to hold the charge steady till the ADC is finished

![[Pasted image 20250911154446.png]]

Using a [[DAC#Voltage Division by Binary Weighted Capacitors|binary capacitor DAC]], we have an inbuilt sample and hold circuit

- The comparator here will have low gain so that the offset voltage is less (offset voltage is gain times the input voltage)
- The bottom plates of the capacitors are first charged by $V_{in}$, while the output capacitor is charged to the offset voltage
- Now, we go to HOLD mode, we ground the capacitors. They are isolated, only the bottom plate is connected to ground, not the top plate, so we don't see the [[RC Circuit]] behaviour, so $-V_{in}$ needs to appear on the top plate
	- Simultaneously, the output capacitor will subtract the output, so the bottom plate will go to $V_{offset}$
- Now, we go to REDISTRIBUTION, which will begin by testing the value of MSB
	- We will connect the largest capacitor to the reference voltage, and all of the others to ground, causing redistribution, causing the voltage to become $-V_{in} + \frac{V_{ref}}{2}$ 
	- Now, the [[Comparator]] will compare, with its positive terminal at GROUND. Comparator's output is why we have successive approximations
		- If the input voltage is negative, we read 1, and we will continue searching in the top half
			- This means that that capacitor will now hold onto $V_{Ref}$
			- If we weren't supposed to have connected the capacitor to $V_{ref}$, we can switch it from $V_{Ref}$ to GROUND, reversing the $0\rightarrow1$ and returning the residu to what it was before
		- Else, we look at the bottom half