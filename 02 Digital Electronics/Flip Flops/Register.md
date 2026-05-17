Shift Registers are used to communicate between 2 processors, where a set of data is shifted across the wire. They are made of many [[Flip Flops]] connected in series

Transmitter parallelly loads, serially transmits

Receiver serially loads, parallelly transmits

The edge of the clock doesn't matter, it can either be posedge or negedge

#application 
[[Arduino]]'s TX, RX are the transmitter and receiver, they use shift register





# Shift Operator

`<<` is called the shift operator, it can shift the position by 1 stage.
# Types of shift

- Logical Shift
	- Left Logical: Here, each bit shifts to the left. LSB is filled with 0, MSB is discarded
	- Right Logical: Here, each bit moves to the right. LSB is discarded, MSB is filled with 0

- Arithmetic Shift
	- Left Arithmetic:  Here, each bit shifts to the left. LSB is filled with 0, MSB is discarded. It is identical to Left Logical for unsigned integers
	- Right Arithmetic: Here, each bit shifts to the right. LSB is discarded, previous MSB fills in current MSB slot. This is used for [[Number Systems#2's Complement|2's complement]]


# Bidirectional Shifter

To get a bidirectional shifter, we just have to add a [[MUX]] 

![[Pasted image 20250206114951.jpg]]

We won't put the direction in the `always@()` as we only care when the clock signal gets updated

# Four Functional Shifter

A good shifter has the following options

- Holding the data
- Loading the data
- Switching direction of shift

Say we have the bit Q1

We will add a 4 input MUX, 

- Left shift goes to Q0
- Right shift is connected to Q2
- Load is connected to the parallelly loaded bit
- Hold is connected to Q1 itself
# Barrel Shifter

This is a shifter that has variable stride.

For an $n$ bit shift register, you'd need a $log_{2}n$ input MUX

![[Pasted image 20250302110814.png]]


# Linear Feedback Shift Register

This is used for pseudo-number generation

Here, two bits are connected to an XNOR/XOR gate and serve as feedback for the next bit

In an $n$ bit LFSR, we will see $2^{n}-1$ in a complete LFSR

LFSR's equation is written in polynomial form, where the powers represent which bits are connected in feedback

#elab 
https://crypto.stackexchange.com/questions/83718/why-are-lfsrs-represented-as-polynomials