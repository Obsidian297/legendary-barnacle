# STM32

STM32 is a series of 32 bit [[Computer Architecture|processor]] [[Embedded System]]

It is a RISC ARM architecture. It operates on 180MHz

# [[Register]] 

Each register can hold 8 [[Bits]]. However, a piece of data contains 32 bits, ie, 4 registers.

MSB will be in the larger order register

- R0 to R7 are low registers
- R8 to R12 are high registers
- R13 is the [[Stack]] pointer, which is used to access the stack [[Memory]]
	- Physically, there are 2 different stack registers:
		- PSP
			- This is only used in thread mode
		- MSP
- R14 is the link register 
- R15 is the program counter

## Special Registers

There are three program status registers (PSR), which show the operating state of the processor

- Application PSR
	- N: Output is negative
	- Z: Output is 0
	- C: Carry out has taken place
	- V: [[Adder#Overflow|Overflow]] has taken place
	- Q: 
- Execution PSR
	- T: Thumb bit, which refers to a 16 bit instruction mode
	- ICI: This refers to 
- Interrupt PSR
	- This calls out [[Interrupt]], the number tells us which exception the processor is handling
![[Pasted image 20260222042826.png]]
# Thread vs Handler Mode
![[Pasted image 20260116120334.png]]
[[OS#Kernel|Refer to Kernel]]


# Instruction Set in ARM Cortex-M Processors

There are 3 ISAs:
- ARM: 32 bit
- Thumb: 16 bit

## ARM Instruction Format

The instructions will be in the format: 
`MNEMONICS {CONDITION} {s} Rd, op1, op2`

- Mnemonic is the short name of the instruction
- Condition refers to the construction needed for the execution
- If "s" is specified, the condition flags are changed

There are no instructions to directly move 32 bit data


- Square Brackets around an information register is a [[Memory]] [[Pointer]]
- `!` refers to write back
	- What this means is say I have `LDR R0 [R1, #4]!`, R1 will contain the memory address at the new location
- `MOV R2, R1` means copying the data of **R1 into R2**
- Here are some flags
	- CC: Carry Clear
		- The instruction is executed if Carry flag is 0
	- CS: Carry Set
		- The instruction is executed if Carry flag is 1

# Multiple Register Instructions

- In these instructions, we can load/store data in multiple registers all at one
- There are a very useful set of prefixes, 
	- IA
	- IB
	- DA
	- DB
- The lowest order register will get the least valu address

## [[Stack]] Instructions

We see how STM operation is very similar to push operation and the LDM operation is very similar to pop operation


- There is a list of alternate conditions:
	- EA/ED means that the current stack [[Pointer]] location will be changed
	- FA/FD means that the current stack pointer location won't be changed

Now, STM instructions makes sense, but if we shift over to LDM, use the acronym: FADA to remember how the stack instructions map over

- FA: Full ascending -> Decrement After
- Outer flip together, inner flip together

# [[Logic Gates|Logical Operations]]

- Bitwise operations
	- AND
	- ORR
	- BIC
	- ORN -> OR NOT $(A + \bar{B} )$
	- EOR -> EXOR
- Shift
	- Refer to [[Register#Shift Operator|shifting]]
	- RRX -> Here, we rotate right, but it's extended to the CARRY bit as well
# Branch Instructions
![[Pasted image 20260209134536.png]]
# Arithmetic Operations


| Instruction | Operation                                |
| ----------- | ---------------------------------------- |
| ADD         | Addition                                 |
| SUB         | Subtract                                 |
| ADC         | Add with CARRY                           |
| SBC         | Subtract with Borrow                     |
| RSB         | Reverse subtract                         |
| RSC         | Reverse subtract with carry              |
| CMP         | compare, this triggers the negative flag |
# If-Then
- The IT instruction is used in Thumb-2 (ARMv7-M, e.g., Cortex-M3/M4/M7) to conditionally execute up to four subsequent instructions based on condition flags.
- It avoids short branches and improves code density.

# Enabling Peripherals

To enable the [[System Clocks]] and other peripherals, the clock needs to be enabled using the Reset and Clock Control unit (RCC).

**Only then will the peripheral operate properly**


Using the AHB [[Register]]s (RCC_AHB1ENR and RCC_AHB2ENR), we can enable the peripherals such as
- [[Pin|GPIO]] ports
- DMA controllers
- Other high speed peripherals

Using the Advanced Peripheral Bus Enable Registers (RCC_APB1ENR and RCC_APB2ENR), we can enable the following peripherals
- [[Timer]]
- [[UART]]
- [[SPI]] and [[I2C]]
- [[STM DAC]] and [[STM ADC]]

# Addressing Mode

1) Immediate Addressing Mode
	1) Here, the operand is a constant encoded in the instruction
2) Register Addressing Mode
	1) Here, the operand is in a [[Register]]
3) Register Indirect Addressing Mode
	1) Here, the register holds the memory location 
4) Indexed Addressing
	1) Here, the effective memory address is obtained by adding an offset to a base address stored in a register
	2) There are multiple types, such as
		1) Immediate Offset
		2) Register Offset
		3) Scaled Register Offset
5) Implicit Addressing Mode
	1) Here, the operand is not explicitly mentioned in the instruction, such as `PUSH` or `POP`
6) Direct Addressing Mode
	1) This is not seen in STM, it is seen in [[8085]]

# Instruction Cycles

The number of cycles that an instruction takes depends on

1) Instruction Type
	1) ALU instructions are fast
	2) Memory instructions are slower, since [[Bus]] access is needed
2) [[Pipelining]]
	1) Fetch -> Decode -> Execute
	2) Ideally 1 instruction per cycle
3) Memory Acess
	1) Load/store takes extra cycles

On top of this, there are special factors to consider, such as number of registers that are being called and the pipeline refill penalty (branch prediction)

- 1 cycle instructions
	- Pure ALU operations
	- No memory or pipeline disruption
- 2 cycle
	- Here, address is calculated and memory is accessed, which causes the memory dela
	- `LDR` takes 2 cycles
- 1 + N cycles
	- Here, we are loading multiple registers
- 2 + P cycles
	- Here, PC is is loaded
	- Since the PC is updated, the pipeline needs to be flushed
- 1 + N + P cycles
	- Here, multiple registers are loaded
	- Branching occurs, causing the pipeline to be refilled
	- `LDM R0, {R1, R2, PC}`
	- If the branch path is not taken, the instruction is completed in a single cycle

# Instruction Size

ARM only supports the Thumb-2 instruction set, which can either be 16 or 32 [[Bits]] in size

While the ARM and thumb instructions can't be interleaved, it is possible to switch between them using the BX, BLX instructions using the Rm bit.

- BX Rm
	- 0 means that the processor changes to or remains in ARM
- BLX Rm
	- It always changes the instruction set
	- The LSB is copied into the T bit of the CPSR