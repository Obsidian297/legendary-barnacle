# Asynchronous FIFO

To address two different clock domains, we can use the following structure

![[Pasted image 20250618231707.png]]

Recall FIFO from [[Data Structures and Algorithms]], this is seen in Queues

Here, to handle the two different clock frequencies, we use FIFO. 

We will use [[Gray Code]] so that there is minimum chance for error. 

#elab 
If we use [[Number Systems|Binary]], and want to go from 5 to 6, we could have errors that lead us to have 4 or 7. Hence, we use Gray Code

[[Synchronizer]] help cross 2 different clock domains

![[Pasted image 20250618232656.png]]

As you can see, this setup using [[Flip Flops]] fixes the issue of metastability.

## Full Empty Condition

If we have $2^{n}$ locations, using $n$ [[Bits]] to represent the addresses is insufficient, as we won't be able to differentiate between full or empty.

Hence, we add one extra bit as MSB.

If the write pointer has wrapped around, it will be at 100..0

If {$\bar{write[n+1]}, write[n:0]$ == read}, then it is full

## FIFO Depth

Sync FIFO can be of any depth

But Async FIFO is limited by gray code

The range is $2^{n-1}-\frac{\text{FIFO Depth}}{2}$ to $2^{n-1} + \frac{\text{FIFO Depth}}{2}$

