This uses [[Karnaugh Maps#Shannon's Expansion Theorem|Shannon's Expansion Theorem]] to make new [[Digital Circuit]]

- Every variable will be available in inverted form as well
- We will be using NMOS as part of the [[MUX]] 
- We will use CMOS [[Inverter]] to restore the logic levels because the NMOS cannot [[Resistor Network|Pull Up]], hence for better [[Noise]] margins
	- The noise margins aren't as good as CMOS, but much better than just using nMOS

The circuit has the following advantages:
- It reduces the Area requirements, which is good for using less interconnects in [[Layout]]
- It reduces the [[Logic Gates]] needed, we don't need a separate OR/NOR, since when one is made, we have the complimented output present
- The delay is data-independent, it is always 1 pass gate and 1 inverter delay, regardless if it's high or low

However, there is a major downside: [[Power]]

There is a very good chance that the input to the [[Inverter]] is less than $VDD-V_{tp}$, which means that the pMOS will always be on, which means that current will always be flowing

To fix this, we can put a pMOS and connect its GATE to the output in [[Feedback]].

Basically, if the output is low, the input was high, which means that the PMOS is high, which means that the input is now pulled to $VDD$

The input-pMOS combo is a [[Pseudo NMOS]] Inverter

Since we don't need the pMOS for a long time, we can use a W/L ratio less than 1 for the pMOS

The main reason this isn't used more is because the $A,\bar{A}$ needs to have the same amount of delay

