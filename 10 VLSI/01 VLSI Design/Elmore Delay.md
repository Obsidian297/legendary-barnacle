By modelling the [[MOSFET]] as [[RC Circuit]], the generalised formula to calculate the delay for the $k^{th}$ [[Capacitance]], it would be:
![[Pasted image 20250908115212.png]]

Say you want to charge a capacitor that is not at the end

Then, you charge up all the terms till that capacitor, and then for the term involving the capacitor of interest, you add up all of the remaining capacitors.
# Types of Delay

- Propagation Delay
- Contamination delay
	- This is the minimum amount of time from when an input changes until any output starts to change its value

We try to take the maximum delay since we can design for the worst case. 

We also use this delay when handling [[STA]]

[[Logical Effort]]
