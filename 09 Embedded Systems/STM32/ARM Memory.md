Here, we are looking how an [[Embedded System]] handles [[Memory]]

For an STM32, it has the following features:
- 4GB of memory
- Harvard [[Computer Architecture]]
- AMBA [[Bus]] Architecture
- There are 4 regions 
	- Code
	- SRAM
	- Peripheral
	- Processor's internal [[Debugging]]
- Supports little endian and Big endian memory systems.
- Bit-addressable memory spaces (bit-banding)
- Aligned and Unaligned memory transfer

![[Pasted image 20260209173600.png]]

- There is a separate bus to handle [[Interrupt]], which allows easy response
# Memory Organisation


![[Pasted image 20260209175521.png]]
![[Pasted image 20260209175607.png]]

## Bit Banding

Bit banding allows us to specifically change 1 bit from the whole word.

An alias region is a larger virtual address space where each word corresponds to exactly one bit in the original region.

- Normally, to change a bit in a word, we would need to reload the word
- However, with bit banding, we are able to directly change the bit without reloading the word

![[Pasted image 20260209180727.png]]

# Misc Endianess

![[Pasted image 20260223182406.png]]

