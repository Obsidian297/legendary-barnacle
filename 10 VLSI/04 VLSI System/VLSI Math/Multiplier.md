# Shift and Add Multiplier

This is a [[Digital Circuit]] where we implement multiplication using [[Barrel Shifter|shifting]] and [[More Complex Adders|adding]]

If the LSB of the multiplier is 1, add the multiplicand to the product, else do nothing. Now, shift the multiplier to the right and the multiplicand to the left, and then repeat the process.

Now, there's a clear design issue here, unlike the adders, both sum and carry are on the critical path.

Each term being added to form the product is called a partial product. The name "partial product" is also used for individual [[Bits]] of the term.

We see how our [[Big O]] becomes $n^{2}$, which is not acceptable for our applications.

# [[Array]] Multiplier

Suppose we multiply two n-bit numbers A and B, where $$A = \Sigma_{i=0}^{n-1}2^{i}a_{i}$$
$$B = \Sigma_{i=0}^{n-1}2^{i}b_{i}$$

We notice the following points:
1. All bits interact with all the bits of the other array
2. This interaction is just the AND of the 2 bits, which is available to us in constant time
3. We can mathematically arrange this as a [[Matrix]]

![[Pasted image 20260424054456.png]]

For small numbers, this design is optimal.

We notice how the critical path contains both CARRY and SUM bits.

We can speed up the multiplier by doing the following:
- We can reduce the number of partial products to be added
- We can add more than two terms at a time using an adder which is optimised for this

# Booth Encoding

Here, we take the partial products 2 bits at a time.

There are 4 cases that the multiplier could take
- 00 -> 0
- 01 -> A
- 10 -> 2A
	- We will change the implementation, instead of a left shift, we will subtract 2A and then asking the next stage to add 4A
- 11 -> 3A
	- To implement multiplication by 11, instead of implementing 3A, what we can do is implement it as 4A-A
	- The current stage can subtract A, and then ask the next stage to add 4A

Now, we just need to check if the MSB of the previous pair is 1. If it is 1, we just need to add 4A.

Essentially, each partial product operates on 3 bits, 2 of its own, and the MSB of the previous partial product.

![[Pasted image 20260424054726.png]]

The issu with this is that there needs to be a sign extension, since we are sometimes multiplying by negative numbers.

Multipliers can be sped up by using adders that aim to add more than 2 numbers at a time.

Say we have $n$ numbers, we will need $\frac{n}{2}$ adders.

# Wallace Adder

Wallace (and other [[Tree]] adders) act in 3 stages

1. Generate all bits of the partial products in parallel
2. Collect all the partial product bits with the same place valu in bunches of wires and reduce these in several layers of adders till each weight has no more than 2 wires
3. For all positions that have 2 wires, take one wire at the corresponding place values to form one number and the other wire to form another number

Now, we simply need to add these two numbers using a fast adder

A **full adder** takes 3 inputs and produces one output of the same weight (sum) and another output of higher weight (carry). It reduces the number of wires at its own weight by 2 and adds one wire at the higher weight

A **half adder** takes 2 inputs and produces one output of the same weight (sum) and another output of higher weight (carry). It reduces the number of wires at its own weight by 1 and adds one wire at the higher weight

- Full adder is represented by a line
- Half adder is represented by a line with a dash

The lower weight dot represents the new sum, while the higher weight dot represents the carry

Split the partial product table into sections, ideally each having 3 inputs. Now, perform the reduction in 2 sections at a time
## Wire Reduction Capability

To avoid redundant bit (which is always 0), we modify the reduction scheme as follows:
- All wires in a column are equivalent
- Make bunches of 3 wires and send each to a full adder
- If 2 wires are left, we need to define the capacity of a reduction layer
	- Let's work backwards: we know that the final layer must have no more than 2 wires.
	- The max number of wires that can be handled in the layer above is the integral part of $\frac{3}{2}d$, where $d$ is the max number of wires in that layer

The capacity for reduction is 2, 3, 4, 6, 9, 13, 19 etc
# Dadda's Method

Here, we use a combination of both full and half [[Adder]]s, which help in reducing the partial products once they are calculated.

Here, we reduce the weight of each column to 2 with as few adders as possible


Follow the capacity for reduction and only pass that many partial products

## Comparison

Both need the same number of layers

| Wallace                                            | Dadda                                                         |
| -------------------------------------------------- | ------------------------------------------------------------- |
| Final addition needs less carry propagating adders | Fewer adders, so less complex and [[Power]]                   |
|                                                    | More pass throughs and smaller adders, which have lower delay |
![[Pasted image 20260424065600.png]]

# MAC

This is Multiply and Accumulate circuits

These compute $A \times B + C$

This is faster than separate multiplication and addition since MAC circuits only need one step of ripple carry addition

![[Pasted image 20260424065038.png]]

# Serial Multiplier

These offer a low complexity and low power alternative to a multiplier circuit

These can either be bit serial or row serial.

Bit serial will need $m \times n$ cycles for completing $m \times n$ multiplication

Row serial will only need $n$ cycles, but will require $m$ full adders later on