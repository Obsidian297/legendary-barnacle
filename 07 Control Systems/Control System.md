This deals with analysing [[Linear System]], [[Response]] and [[Feedback]] 


# Transfer Function

#refer 
[[OpAmp with Capacitors#Transfer Function|Transfer Function]]

$$H(s) = \frac{\mathcal{L[output]}}{\mathcal{L[input]}}\bigg{|}_{\text{0 initial conditions}}$$

1. The transfer function of a system is a mathematical model in that it is an operational method of expressing the differential equation that relates the output variable to the input variable. 
2. The transfer function is a property of a system itself, independent of the magnitude and nature of the input or driving function. 
3. The time [[Response]] is determined from the location of the [[Singularity|poles]] of $H(s)\mathcal{L}[input]$ and by evaluating the [[Residue]]


#caveat 
The applicability of the concept of the transfer function is limited to time-invariant, [[Differential Equations]] [[Linear System]] where the [[Laplace Transform]] is applicable

#caveat 
The [[Singularity]] of a transfer function give the steady state behaviour of the system, while the zeroes let us perform [[Frequency Response#Transient Analysis|Transient Analysis]]




# Open Loop vs Closed Loop

Closed Loop refers to when feedback is present in a system. Feedback tells us what changes in the system.

Open Loop refers to when the output doesn't affect the input

It should be emphasized that for systems in which the inputs are known ahead of time and in which there are no disturbances it is advisable to use open-loop control. 

Closed-loop control systems are useful for when we can't predict the future parameters or there are unstable system components. 

## Gain

![[Pasted image 20250128101825.png]]
![[Pasted image 20250128101846.png]]

## Mason's Gain Formula

Following are the rules

1) The valu of the variable designated by a node is equal to the sum of all signals entering the node $$x_{i}= \Sigma_{j=1}^nA_{j}x_{j}$$
![[Pasted image 20250128110850.png]]

2) The valu of the variable designated by a node is transmitted to every branch leaving that node $$x_{j}= A_{j,k}x_{k}$$
![[Pasted image 20250128110910.png]]

There are two types of nodes

- Input nodes which only have outgoing branches
- Output nodes, which only have incoming branches.  

Now we come to path, similar to [[Graph|Euler Circuit]]. There are several types of branches

- A forward path is one where no node is repeated
- A feedback path is one which cycles back onto the same node
	- A self loop is a feedback path that loops onto itself

This leads us Mason's Gain Formula
$$T = \frac{\Sigma P_{i}\Delta_{i}}{\Delta}$$

Where
- $P_{i}$ is the $i^{th}$ forward path gain
- $\Delta = 1-$ (sum of loop gains) + (sum of loop gains with two non touching loops) - (sum of loops with three non touching loops) ...
- $\Delta_{i}$ is evaluated when all $P_{i}$ nodes are removed



# Block Diagram

This shows how [[Signals]] interact with a [[System]]

## Creating a Block Diagram

Here, focusing on [[Electrical Engineering]], we will be looking at [[Modelling Circuits]]

1) Write the mathematical equations dictating the system
#caveat 
Take zero initial conditions

2) Take the Laplace Transform

It is important to note that blocks can be connected in series only if the output of one block is not affected by the next following block. If there are any loading effects between the components, it is necessary to combine these components into a single block.

## How to simplify?

1. Combine blocks in cascade (they are multiplied) 
2. Combine all parallel blocks. (they are added)
3. Eliminate minor feedback loops. 
4. Shift summing points to the left and take-off points to the right of the loop. 
5. Repeat above steps till a canonical form is reached. 
6. Simplify the canonical form to get the transfer function




# Modelling Systems

- Timing Belt is analogous to [[Transformer]]
- Gear Train

# Routh's [[Stability]] Criteria 

This is applicable for polynomials of finite terms

![[Pasted image 20241218223802.png]]

If there are no sign changes, then the system is stable

The number of sign changes in the first column tell us the number of roots in the right hand side of the s-plane

If a row becomes 0 (only the odd coefficient can become 0), then that means that 2 of the roots are complex conjugates of one another

To find the stability of the system, take the derivative of the polynomial formed by the second row and insert it into the row where everything became 0

## Oscillatory Frequency

To find the oscillatory frequency, find the roots of the auxiliary equation 

## Relative Stability

If we want to check the stability about a particular point, we can shift the s-plane axis.

## Subbing Epsilon

If the zero pivot element is there, but the row has non-zero elements, substitute that 0 with a small positive number $\epsilon$


# Limits of Classical Control System

- Applicable to [[Linear System]]
- Doesn't give internal behaviour of the system
