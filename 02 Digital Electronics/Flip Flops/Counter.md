# Modulus

This is the number of states that the counter can reach in.

A 4 bit counter has MOD = 16 (ie, $2^{4}$)

# Asynchronous Counter

The aspect here is that the output of the first [[Flip Flops#JK Flip Flop|JK Flip Flop]] is given to the input of the next JK Flip Flop

We are using the togglability of the flipflop

We are looking at the edge of the previous bit to toggle the clock.

![[Pasted image 20240505153446.png]]

We see that the frequency is halved in each successive bit

It doesn't matter if it's posedge or negedge 
# Synchronous Counter

![[Pasted image 20250221124000.png]]
![[Pasted image 20250221124332.png]]
Using [[Logic Gates]], we can create specific MOD counters.

Here, all flip flops work on the same clock. It is level triggered. 

To give an asynchronous up counter
- $\textbf{Q -> negedge trig}$
- $\textbf{QBAR -> posedge trig}$ 

To make sync down counter, the behaviour remains the same if the clock is changed to negedge.

To make a sync down counter, 

- Connect QBAR with ANDs



# Is the reset sync?

We can figure out if a reset is a/sync

If the reset is occurring the moment when the condition becomes tru, it's async (think of MOD10's async reset happening at 10)

If the reset condition occurs at the clock edge after the condition becomes true, it's sync

For a clock of a specific mod, say $k$, ie, it counts from $0 \rightarrow k-1$, we should do the following

- For an async clock, we hit the reset at $k$, allowing $k-1$ to get a full clock cycle
- For a sync clock, utilise a sync reset
# Global Reset

When implementing a global reset, add a signal into the already existing reset circuit using an OR gate.

If we are implementing an active low reset, use a NOT gate



