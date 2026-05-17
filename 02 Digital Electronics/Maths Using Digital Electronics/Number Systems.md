# Decimal in different Number Systems

Say we have ${67.24}_8$ 

In decimal, this will be converted as such

$X_{10} = (6 \times 8^{1}) + (7 \times 8^{0}) + (2 \times 8^{-1}) + (4 \times 8^{-2})$

# BCD

Here, we represent each digit separately in a number in its binary form, represented in 4 bits

For example, 13 will be represented as $0001 \space 0011$ 

## Adding with BCD

Simple addition rules follow

#caveat 
However, if while adding, the encoded digit crosses 9, we will add 6 

This carries 16, which is the most 4 bits can represent

## Types of BCD

1. ****8421 BCD (Natural BCD):**** Nonoverlapping; each decimal digit is represented in 4-bit binary. _****Example: Decimal 7 = 0111****_
2. ****Excess-3 BCD:**** Each decimal digit is incremented by 3 before being converted to binary; it is very commonly used for error detection. _****Example: Decimal 0 = 0011****_
3. ****Packed BCD:**** Two decimal digits are represented in one byte; that is, 8 bits are used. _****Example: Decimal 75 = 01110101****_
4. ****Unpacked BCD:**** One decimal digit per byte; the lower nibble represents the digit. _****For example: Decimal 7 = 00000111****_
5. ****Gray Coded BCD:**** Ensures that only one bit change between two consecutive decimal digits to prevent errors.
6. ****2421 BCD(Aiken Code):**** The weights assigned to each number are 2,4,2,1. There is no repeated way to write a number since the representations for the digits 0-4 are complements of 5-9


# 2's Complement

To obtain the 2's complement for a negative number, you do the following steps

1) Convert the number into binary
2) $1 \rightarrow 0$ and $0 \rightarrow 1$ (this is called 1's complement)
3) Add 1 to the 1's complement

When the MSB is 1, the number is negative

When the MSB is 0, the number is positive

#caveat 
While converting a number from 2's complement to 
For example, $1010$ becomes $-(1 \times 2^{3}) + (1 \times 2^{2}) = -6$

#elab 
The reason why we prefer 2s complement over signed bits is because in signed bits, 0 has two representations

## Addition using 2s complement

1) We take the 2s complement of the negative numbers
2) In a common place, if there's a one, the final output on that place will have a 1
3) Now take the 2s complement of the output
4) If the final output has 1 at the start, it will be a negative final answer

# Doubling 

Let $A$ be a number, represented $a_{n}a_{n-1}...a_{1}a_{0}$

$2A \rightarrow a_{n}a_{n-1}...a_{1}a_{0}0$

# Weighted Code

Weighted code will have a fixed weight for each position

A weighted code is self complimentary if the sum of the weights is 9