# Direct Form

![[Pasted image 20251027085402.png]]

I can split the system into a cascade of two different [[Differential Equations#Order|Order]] systems.

This has two advantages:
- Due to finite number of [[Bits]], I cannot implement every multiplicand necessary
	- This leads to truncation or rounding, which leads to difference in stability  
- As a result, [[Singularity|Poles]] are changed

[[Digital Filter]] can be implemented using 
- DF1
- DF2
- Transpose
	- Summation becomes adders, adders become summation, input and output are swapped