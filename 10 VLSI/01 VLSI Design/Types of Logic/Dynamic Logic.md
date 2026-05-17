To optimise the logic, we can clock the [[Pseudo NMOS]]

We will use a [[Capacitance]] to store the logic state.

- When the clock is low, pMOS is ON, the load capacitance is charged to 1
- When the clock is high, nMOS is ON, and then if the logic is right, then the capacitor will discharge

However, there is a massive issue, false 1 can cause the output capacitance to charge.

The overall issue is clear, we are reading the output when it isn't valid. Hence, using a multi-phase clock, we can fix this.

We need at least 3 clocks:
1. Precharge
2. Evaluate
3. Valid

Usually, we use 4 clocks, where there are 2 valid states

We can use [[Flip Flops]] to generate the 4 clocks

Here is an implementation

![[Pasted image 20251103042005.png]]

# Zipper Logic
# Domino Logic