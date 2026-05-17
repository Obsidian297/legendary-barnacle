This is type of [[Memory]] commonly used in VLSI

It is a cross-connected [[Inverter]], as seen in [[Comparator]], with additional [[MOSFET]] used for accessing data.

![[Pasted image 20251014155857.png]]

![[Pasted image 20251014155950.png|800]]

There are three points when the input = output

- 0
- VDD
- VDD/2
	- However, this point is metastable, since a small amount of [[Noise]] will push it to the extremes.

 Due to positive [[Feedback]], any input will go to the extremes

The [[Comparator]] will sense millivolts of change between the bit and bitbar lines.

We must ensure that the M5,M6 transistors are sized properly. Else, the discharging can cause a **read upset**, where the charge injection causes the bit to flip

The MOS in the inverters must be as small as possible, allowing the M5,6 to be as large as possible.

Now, we want to ensure at the output voltage never goes above the threshold, making it so that the noise doesn't bring it to the metastability state.

Equating currents, we get the min ratio $\beta = \frac{K_{1}}{K_{5}} = \frac{(VDD-2V_{Tn})^2}{V_{Tn}(2VDD-3V_{Tn})}$

## Writing

Since when we want to write, the write line activates for an entire row

When writing, the bit and bitbar lines of that specific column will be [[Dual Rail Logic]], while every other column will undergo a read cycle.

To write, we will pull the other inverter to the complimentary value. 

This makes it so that, while designing

- Use read-upset to figure out M5,M6 and NMOS sizing
- Use write logic to figure out M5,M6 and PMOS sizing

# How to use SRAM

## Read Cycle

To read the memory, the address is decoded.

As mentioned above, the row decoder makes the word select line high

The [[Memory]] generates a pre-charge pulse which charges the bit and bitbar lines to high. We will keep a MOS that shorts the two lines to ensure that HIGH was reached

The column address decoder connects the bit and bitbar lines to the [[Sense Amplifier]]

Now, the cross-coupled inverters are connected to the bit, bitbar lines.

One of the outputs of the cross-coupled inverters will be high, and the other will be low.

The low line will begin discharging, which the [[Sense Amplifier]] will detect.

If a change in voltage is detected in the bit line, then the bit stored is 0.

If the change is in the bitbar, then the bit stored is 1.

The digital data is buffered into a [[CMOS Design#Tristate Buffer|tristate buffer]] and only read in the read cycle.

If read time takes too long, then the discharge can cause both bits to be 0.

To avoid this, the necessary ratio is $$\beta = \frac{(VDD-2VTn)^2}{VTn(2VDD - 3VTn)}$$
## Write Cycle



