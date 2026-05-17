# Need for Pipelining

Typically, a common bus is used for data and instructions. However, this can easily become overwhelmed.

To overcome this, we could use 2 buses, one for data and another for instructions. This runs into 2 issues:
1) 2 [[Bus]] are expensive
2) Instructions are called less often than data, so we aren't making optimal use of the buses

We could store constants along with the instructions, leading to better bus balancing

We can model the operation of the processor as an [[FSM]]
![[Pasted image 20260211014559.png]]


Latency is the difference between the time when the data enters and result comes.

Throughput is the count of number of operations that can be done in one time.

We can't improve the latency, but we can improve the throughput, as we can split a task into smaller tasks, and then stagger tasks.

Pipelining is useful for repetitive tasks.

## Resource Reservation

We can keep track of each piece of hardware in the form of a reservation table

While analysing the system to pipeline, we need to keep the following things in mind:
1. We need to keep the order of operation in mind
	1. Sometimes, some operations are independent, so then, we can change the order
2. If a resource is busy, we cannot use the resource in the same cycle

Sometimes, we will compromise on the latency to increase the throughput

## Finding the Optimal Solution

Here are some important terms:

1. The sample period (SP) is the minimum gap between launching a new operation
	1. The sampling period need not be constant, the SP can cycle through a finite set of values. 
		1. We can define the average SP (ASP) as when the next instruction can be used
		2. The minimum value is called the MASP
			1. **MASP is given by the maximum number of cycles for which the busiest resource is being used**
			2. If the MASP matches the ASP, the system is optimal
2. The whole pattern repeats every few cycles, this is called the period (p)
3. For each cycle, we will construct a generator set $G$, which will contain the elements, their sum taken two at a time etc, modulo the periodicity
	1. #elab Think of this as marking when the resource is being used
4. From the set $G$, we will take the compliment from the set $[0\rightarrow p-1]$ and include 0 in the set. This set ill be called Source $S$
5. From each cycle, we will create the Design set $D$, where if $a, b \in D$, then $|a-b|\in D$
	1. Note that the design sets don't depend on the reservation table
6. For each resource, we will construct row [[Vector]], which contains the values when the resource is busy
7. Now, after computing the row vectors, we will shift according to the following rules
	1. For the first element, we would like to align the first element of the Row Vector and the Design Vector
		1. Think of this as shifting the start of the cycle, the start is flexible
	2. For the other elements
		1. If the row vector element isn't aligned with the design:
			1. If the row vector's operation is happening before $D$'s, shift the row vector rigidly till the match
			2. Else:
				1. Add sufficient multiples of $p$ to $D$ such that that index aligns or overtakes $R$
					1. We add multiples of $p$ because the design set shows the moments when the resource is free, $p$ is the period of the cycle
				2. Add the same number to $D$ beyond that entry
				3. Now, use the rigid shift

There are important #caveat 
1. Since we are optimising row by row, we aren't guaranteed causality
# Types of Pipelines

There are two types of pipelines:
1. Rigid
	1. Here, there is no delay between information, we always know when the next data arrives
	2. This is economically preferred, since even adding a single buffer requires many [[Flip Flops]]
2. Elastic
	1. Here, we have queues to handle data coming at various delays
	2. Use this when the instruction set architecture has variable resource utilisation 




# Branch Prediction
## Basic Concept

If a branching path is taken, the instructions that in the [[Computer Architecture|F->E->D]] pipeline need to be changed. This is called pipeline refill.

After the branch, the pipeline becomes empty, which takes 2-3 cycles to recover.

- This 2-3 number is variable, it really depends on the ISA, like in [[ARM ISA]], it'll take 2-3 cycles
	- In a 4 stage pipeline, the penalty increases to 3-4 cycles
- Another reason is [[Memory]], accessing the instructions takes time, which will take time to process
## Hazards

Typically, the hazards in pipelining are related to cardinality violation, such as read memory happening before the write back.

1. Data Hazard
	1. Here, the instruction depends on the result of a previous instruction
	2. This is handled by adding stall cycles
2. Structural Hazard
	1. Here, two resources need the same hardware access
3. Control Hazard
	1. Here, the CPU doesn't know which instruction to execute next