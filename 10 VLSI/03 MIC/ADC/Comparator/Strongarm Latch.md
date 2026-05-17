#Sources https://www.seas.ucla.edu/brweb/papers/Journals/BR_Magzine4.pdf

This is a type of [[Comparator]]/[[Flip Flops#Latch|Latch]], which provides rail2rail response at X-Y

# Design
![[Pasted image 20260307190005.png]]

We see the following [[MOSFET]]:

- M1-M2 is a clocked [[Differential Amplifier|differential pair]]
- M3-M4 and M5-M6 are a cross-coupled pair
- S1-S4 are precharge [[Switch]]es



# Functionality

We will divide the functionality in 4 phases

1) Here, the clock is low, all the [[Capacitance]] associated with the MOS are charged up
2) Now, clock goes low, which means that M1, M2 turn ON, drawing differential current. This is the phase where there's voltage gain. Here, $|V_{P}-V_{Q}|$ can exceed the difference at the input terminals
3) As $V_{P},V_{Q}$ fall to $VDD-V_{tn}$, the differential pairs are pushed into saturation, allowing more amplification to take place
4) The output voltages keep falling until they reach $VDD-|V_{tp}|$, which pulls M5-M6 into saturation, causing the circuit to go into positive feedback

# Relevant Questions

1. How to do input referred [[Noise in Analog Design]]?