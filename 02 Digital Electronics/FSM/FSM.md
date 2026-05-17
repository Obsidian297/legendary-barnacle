Implicitly, we assume that this is a synchronous FSM

These capture the problem statement as a [[Graph]] and then convert it into a [[Digital Circuit]]

- Finite: A countable set of states we want the system to have
- State: A particular value we want the circuit to hold
- Machine:  Hardware implementation

FSM consists of [[Flip Flops]] and [[Logic Gates]]. The logic gates determine the next state's logic.

We see that next state variables are a function of the inputs and the present state.

- Moore Machine: the output is a function of the present state
- Mealy Machine: The output is a function of the present state and the inputs. 

#elab 
Mealy machines can only work if the inputs are synchronous

Make sure that the desired pattern is of overlapping or non-overlapping behaviour
![[Pasted image 20250320114331.png]]

FSMs work the same if they are posedge or negedge
# State Diagram

Here, we represent the states of the circuit with circles, and the arrows represent the clockedges.

Make sure that the number of arrows coming out of a circle has $2^{n}$

Remember to specify the reset state.

The state inside the circle will be represented as for Moore Machine $$\text{state}/\text{value of the output}$$
This tells us that the output will be constant for that duration.

Arrows in Moore Machine will be

$$\underbrace{\rightarrow}_{\text{change in input}}$$

However, in Mealy machine, we will use arrows to state the value of the output, since the next state is dependent on the output as well.

Arrows in Mealy Machine will be

$$\underbrace{\rightarrow}_{\text{change in input/change in output}}$$

We typically prefer Moore Machines due to 

- It can handle both a/synchronous inputs
- They are more stable

However, Moore Machines take more hardware as Mealy Machines can make early decisions due to having access to the output as well

#elab 
Why are Moore Machines more stable?

This is because the output will remain stable for the entire clock cycle.

Mealy Machines are susceptible to [[Hazard]]

# Implementation 
## Process

1) Make the state diagram
2) Make the state table
3) Encoding
4) 

## Types of Encoding

- Regular encoding
- [[Gray Code]]
- Hot Encoding (ie, implementing using a [[Decoder]]), number of states is number of [[Bits]], and each state is represented by ..00100...
  
  IE, if I have 3 states, my states will be 100, 010, 001

The number of bits we use for the encoding tells us about the number of [[Flip Flops]] for the implementation

[[Verilog]] internally optimises the code, so we can just use [[Verilog#If-Else|If-Else]] statements to simplify our job.

## Timing Diagram

In a Mealy machine, in a given clock cycle, the states should change once the inputs have settled down 

# Making [[Counter]]

Using FSM, we can make any type of counter

Using JKFF makes the next state logic much easier