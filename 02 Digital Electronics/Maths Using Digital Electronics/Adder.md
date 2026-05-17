This is a [[Digital Circuit]] that adds numbers. They are part of the arithmetic logic unit.

# Half Adder

Half adder is a circuit that can only add 2 bits. We assume that the initial carry is 0

![[Pasted image 20250108214821.png]]

Here, we are using [[Logic Gates#XOR|XOR]] gate 

# Full Adder

Full adder is different as it includes a carry bit
$$s_{i} = x_{i}\oplus y_{i}\oplus c_{i}$$
$$c_{i+1} = (x_{i}\cdot y_{i})+(c_{i}\cdot (x_{i}\oplus y_{i}))$$
We can also implement $c_{i+1}$ using a majority counter
# Ripple Adder

This adder works how we manually add numbers, adding the least significant [[Bits]] and then working left words.

Essentially, each digit will be its own full adder, which will then feed the carry to the next digit's adder. This type of adder has a large propagation delay

Also, it's important to note that this adder works assuming that $c_{o} = 0$

# Overflow

Overflow occurs when two numbers in [[Number Systems#2's Complement|2s complement]] are added. Here, 2 positive numbers are added and they give a negative number of vice versa
When we are adding 2 $n$ bit numbers, we will need $n+1$ bits.

In an adder, the $c_{out}$ takes care of this

$$overflow = c_{n} \oplus c_{n+1}$$


# CLA Adder

This adder avoids the propagation delay as it parallelly computes the addition if the carry was 0 or 1.

It brings this all together by using [[MUX]] as an if/else 

![[Pasted image 20250126014028.png]]


# Subtractor

Using [[BITWISE Operators]], ~x = -x-1

Basically, we will simply add the first number to the [[Number Systems|1s complement]] and have the initial carry as 1.

Using an XOR, we can figure out if we are adding or subtracting. We will be having a control variable `CTR`

If CTR is 0, then the regular addition will take place (as $A\oplus 0 = A$). We can also say that $c_{in}$ will be 0

Similarly, if CTR is 1, then subtraction takes place.

![[Pasted image 20250128192229.png]]

It is important to note that if we are subtracting and COUT is 0, this means that the number is in 2s complement form.

To avoid this, we can take the output to be a signed integer, and XOR the mode and cout

- If it's addition, mode is 0 and $cout\oplus 0 = cout$
- If it's subtraction, mode is 1, and $cout \oplus 1 = \bar{cout}$, which means if cout is 1, the output is positive, and if the cout is 0, the output is negative
# Multiplier

Since multiplication is just repeated addition, we can create a multiplier circuit

Understand that multiplication is just an AND gate between the bits

![[Pasted image 20250222091048.png]]

![[Pasted image 20250222091058.png|700]]



