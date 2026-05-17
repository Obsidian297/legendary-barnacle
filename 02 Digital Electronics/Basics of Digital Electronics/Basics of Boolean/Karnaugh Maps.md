# Shannon's Expansion Theorem
This is also called [[Dual Rail Logic]]

According to Shannon's theorem, any [[Boolean Algebra]] function $F(A,B,C...)$ can be represented as $$F = AF_{A} + A'F_{A'}$$where $F_{A}= F(1,B,C...)$ and $F_{A'} =F(0,B,C...)$

This is helpful for [[MUX]] questions

# Indexing

![[Pasted image 20240423101955.png]]

MSB (most significant bit comes on the left)
# Sum of Products

SOP refers to sum of products, ie two products, which then undergo a function with each other

Here, we club together groups of 1 present on a table in groups of powers of 2 (1, 2, etc), and then we try to write down the changing variables to give the output shown using [[Boolean Algebra]]

$\Sigma (a_{i}....)$  refers to all the places on the K-Map that have value of 1

This is called minterms

Minterms contain all the variables present

Make sure that the function identity stays the same, ie, each of the terms stays in the same order

# Don't Care

These are values represented by $d(a_{i}...)$ 

These values can be assigned either 1 or 0 according to the person's convenience.

This is a purely a tool for logic simplification. Once we are implementing the circuit, we must assign a valu to the don't care block.

# Product of Sums

Here, we club together 0 in groups of powers of 2 (1, 2, etc)

This is formed using maxterms

$f(x_{a}, x_{b} ...) = \Pi M(a, b ...)$

The reason we club the zeroes in product form here is so that the whole function's valu is 0 for the given maxterms.

Here, we'll sum up the [[Bits]] individually.

# Further Simplification Techniques

## Functional Decomposition

## * Product

