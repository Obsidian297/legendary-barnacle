[[Digital Circuit#Multiplexer|Multiplexer]] or MUX form an integral part of a [[Digital Circuit]]

This is a circuit that lets us choose which valu we are receiving among $x_{1}, x_{2}$, ie, if the control signal is 0, we get $val(x_{1})$, if the control signal is 1, we get $val(x_{2})$

![[Pasted image 20241211004947.png]]

This is the hardware implementation of [[If]]
# MUX Tree

A MUX tree is where circuit is designed only with MUX, no use of other [[Logic Gates]]

# Demultiplexer

This is used to keep track of [[Bus]]

This is very similar to [[Decoder]], in fact, they are sold as the same IC. The difference is that the decoder must output a 1 when it is enabled. 

# Lookup Table

This helps us implement truth tables

In LUT, we only have [[Karnaugh Maps#Sum of Products|minterms]]

LUTs are multiple input, single output devices

#onpaper 
While running an [[FPGA]] implementation, we will see a variety of LUTs.

LUTn, where n is an integer, represents the number of inputs of the LUT. Like, an LUT2 is a 2 input LUT

