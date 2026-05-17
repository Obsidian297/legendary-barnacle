Using [[MOSFET]], we can create [[Logic Gates]]

CMOS Design seems to follows the following design philosophy

- PMOS and NMOS are used together (same number)
- If PMOS are in series, NMOS are in parallel


In CMOS circuits, no current flows, and hence no power is dissipated under steady state conditions


![[Pasted image 20241120023251.png]]

**PMOS have dot**

In CMOS, there will be a PDN (pull down network), created with NMOS, which will pull $V_{f} \rightarrow$ [[Ground]]

There will be a PUN (pull up network), created with CMOS, which will pull $V_{f}\rightarrow V_{dd}$

![[Pasted image 20241211033744.png]]
# CMOS Logic Gate


![[Pasted image 20241120013911.png]]

![[Pasted image 20241120014011.png]]

As we can see, in NAND, NMOS is in series, so PMOS is in parallel.

# [[Feedback#Buffer|Buffer]]

![[dNla7.gif]]

## Tristate Buffer

![[Pasted image 20241211163445.png]]

$Z$ represents high impedance state, where no OUTPUT is driven, ie, the circuit is open

When Enable is 0, the [[Inverter]] provides high impedance.

This is highly useful for [[Bus]] design

A 2 way-[[MUX]] can be made using this
# Tiny XOR

Using pass gates, we can make a compact XOR circuit

We will use an [[Inverter]], which then acts as a power supply for another inverter and a transmission gate.

If A is 0, then the second inverter acts as a source follower and passed the input B. To achieve better [[Noise]] margins, we will have B passed through a transmission gate.



# [[Flip Flops#Latch|Latch]]


![[Pasted image 20250608184220.png]]
![[Pasted image 20250608193901.png]]

# [[Flip Flops#D Flip Flop|DFF]]

![[Pasted image 20250608200031.png]]

Say we want a reset. Then, we can use NOR gates for the following design

Now, the reason we use two NOR is because if we just have a reset at the SLAVE, then by the next clock cycle, we will get the previous state. Hence, we will reset it in the lower master inverter 

![[Pasted image 20250920115031.png]]

#caveat 
We will never design with an asynchronous reset.

# Transmission Gate

![[Pasted image 20250608184044.png]]

We use both NMOS and PMOS so that we get a clean transmission no matter if it's 0 or 1

The unique thing is that this is bidirectional, as seen in [[Sample and Hold Circuit]]

# Voltage Transfer Characteristics

![[Pasted image 20250802022532.png]]

# Fan-Out

This refers to the number of standard loads that can be connected to the output of the gate without degrading its normal operation. $$Fan_{out} = min(\frac{I_{OH}}{I_{IH}},\frac{I_{OL}}{I_{IL}})$$
# Noise Margin

This refers to the max [[Noise]] voltage that can be added to the input signal so that there is no undesirable change in the circuit output
![[Pasted image 20250802022828.png]]

# Latchup

![[Pasted image 20250802023341.png]]

