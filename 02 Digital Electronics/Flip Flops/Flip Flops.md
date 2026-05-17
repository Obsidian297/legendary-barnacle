Flip Flop is a bistable multi-vibrator that gives two outputs, the normal output $({Q})$ and the inverted output $(\bar{Q})$, created using [[Logic Gates]]

If the FF is said to be high, it is assume that $Q$ is high

![[Pasted image 20250222124239.png]]
## Issue with Mechanical Switches

Mechanical switches don't immediately latch onto the switched state, they often bounce around, meaning that the new signal isn't always fully clear.

# Latch
## Working

The principle behind its working is that NAND logic gate outputs a 1 **if any input is 0**

## Logic Table

![[Pasted image 20240423110757.png]]

When inputs are 0-0, we cannot say with surety what state the latch will hold 
## Setup
1. We assume SET, RESET are at high

## Case by Case

1. This condition is the normal resting state, and it has no effect on the output state. The Q and outputs will remain in whatever state they were in prior to this input condition. 
2. This will always cause the output to go to the state, where it will remain even after SET returns HIGH. This is called **setting the latch**.
3. This will always produce the state, where the output will remain even after RESET returns HIGH. This is called clearing or **resetting the latch**. 
4. This condition tries to set and clear the latch at the same time, and it produces If the inputs are returned to 1 simultaneously, the resulting state is unpredictable. **This input condition should not be used**.

## Alt Symbols
![[Pasted image 20240423152924.png]]

# Latch vs Flip Flop

 - Latch is level triggered
 - Flip Flop is edge triggered

![[Pasted image 20250127123402.png]]

If the master stage is a gated D latch, then it behaves as an $\textbf{edge-triggered flip-flop}$. 

If the master stage is a gated SR latch, then the flip-flop is level sensitive
# Asynchronous System

This is a digital system that has a clock (independent periodic voltage) distributing over the system

The clock consists of two parts, the positive going transition (PGT) and the negative going transition (NGT).

**Both system and signal can be asynchronous**
# SR Gated Latch

![[Pasted image 20240423155114.png]]

1) The NGT have no effect on the output
2) R, S have no effect until there is PGT
3) Clock allows the FF to respond to S,R at the edges 

![[Pasted image 20240424115253.png]]


0-0 is the forbidden state as it puts the flip flop in the situation where if the next state is 1-1, the two cross coupled NANDs will fight to go to 0
# JK Flip Flop

![[Pasted image 20250130120346.png]]

JK flip flop works just like the SR Flip Flop, but it avoids 2 major pitfalls:

1) S = 0 = R condition is avoided
2) If Set or Reset change state while the enable (EN) input is high the correct latching action may not occur in the SR Flip Flop

![[Pasted image 20240423230210.png|600]]

Toggling means that $Q, \bar{Q}$ switch values

#caveat 
JK-Latch cannot be created as otherwise, the values keep getting toggled


|  J  |  K  |    Bit Change    |
| :-: | :-: | :--------------: |
|  0  | $X$ | $0\rightarrow 0$ |
|  1  | $X$ | $0\rightarrow 1$ |
| $X$ |  0  | $1\rightarrow 1$ |
| $X$ |  1  | $1\rightarrow 0$ |

## Toggle Flop

Here, JK are shorted. Here, the only values that can be held are 
- 0-0, which is hold
- 1-1, which is toggle


# D Flip Flop

D stands for Data

![[Pasted image 20240423233348.png]]

$D \neq Q$

D is independent, Q is synchronised D

- When CLK is 0, the values are held

 To implement a `posedge` DFF, we will negate the clock in the master latch.

`preset` means that the values are set to 1
`clear` means that the values are set to 0

If there is a bar on top of a signal, that means that it is active low, ie, the signal will only function when it is 0. This means that we have to the keep the value at 0. We will add a bubble in the connection for the active low reset

![[Pasted image 20250219174854.png]]

Gate Level Design

![[Pasted image 20250219175658.png]]

## Applications

1) Parallel Data Transfer
2) Carrying over in binary addition

# Intra-conversion of flops

1) Understand the behaviour of D, T, JK FF
2) Make the truth table for required flip flop
3) Make the truth table for the available flip flop
4) Make the Karnaugh map

# Designing [[Digital Circuit]]

When to use each FF

- Use DFF for data transfer, like [[Register]]
- Use TFF for [[Counter]]
- Use JKFF for general uses
