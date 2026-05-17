This is a [[Digital Circuit]] that is very helpful when doing multiplication.

Say I am multiplying some number by $10_{2}$, I just need to shift the [[Register]]s by 1 place. However, this is quite slow. To overcome this, we can use a barrel shifter, which can help making shifting and rotating numbers very quick.

# Why to Rotate?
#elab 
Rotating [[Bits]], especially through the CARRY is very helpful since it allows us to get pick out specific bits, which can be helpful for decoding instructions or for the [[ARM Memory#Bit Banding|bit banding]].

Hence rotate, especially through the CARRY register is very helpful

# How to implement

We can implement shifting in 0 clock cycles.

Say I have a hardware where I am constantly shifting by 4 bits. I can just connect a wire 4 registers down, achieving the shift instantly.

However, it's important to note that we will get instant shifting only if the shifting amount is constant.

We will connect each register to a [[MUX]], which will then be connected to every register as well as the mirror register.

However, don't forget [[Logical Effort]], if a MUX is connected to that many gates, the [[Capacitance]] load will be incredibly high. Not only this, but every data bit will be highly loaded.

We could take a page from [[More Complex Adders#Tree Adder|Tree Adders]] and use a [[Tree]] implementation, creating a logarithmic barrel shifter.

Say I have 8 bit data. I can meaningfully shift/rotate between 0 to 7 registers. 

I will implement the shift amount using Binary, and then shift accordingly.

Say I want to shift by 5 registers, that is $101_{2}$

I will see which bits are $1$ and then shift accordingly, so I will shift by 4 and then shift by 1.

We will have a MUX for each shifting bit.

- For rotating, I can connect the first layer of MUX with the input and the same input shifted by 4
- For shifting, I will wire half of the relevant side by 0 in the first layer, quarter of the relevant side by 0 in the second layer and so on

Instead of having a separate hardware for rotating and shifting, we can simply MUX the initial operation

![[Pasted image 20260424032342.png]]
$$\text{Diagram from Right Rotate}$$