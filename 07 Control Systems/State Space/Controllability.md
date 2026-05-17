In [[Control System]], when using the [[State Space]] model, we need to implement [[Controller]] in the system

For Controllability, every one of the input variables must be controllable

We have two types of controllability: 
- State 
- Output

The process is said to be completely controllable if every state variable of the process can be controlled to reach a certain objective.

Simply put, if one of the state variable is independent of the control input, then there would be no way of driving this particular state variable to a desired state in finite time by means of a control effort, ie, the vector $x(t)$ can be changed from any variable to any other set of alues.

Just by looking at the state equation, it is not easy to say if a state variable is controllable or not.
# Input Controllability
For the system described by the above state equation to be completely state controllable, it is necessary and sufficient that the following $n \times nr$ controllability [[matrix]] has a [[Row + Column + Null Space#Rank|rank]] of $n$. Refer to [[Inverse Equivalence]]

$$S = [B \quad AB \quad A^{2}B \quad ... \quad A^{n-1}B]$$

The condition for the complete state controllability can be stated in terms of the transfer function. 

It can be proved that a necessary and sufficient condition for complete state controllability is that no pole-zero cancellation occurs in the transfer function. If cancellation occurs, the system cannot be controlled.
# Output Controllability
The output s said to be completely output controllable if the following matrix has rank $m$ 

If any of one of the states cannot be observed from the measurements of the outputs, the state is said to be unobservable, and the system is not completely observable.

Every change in the input variable will result in a change in the output variable

$$[CB \quad CAB \quad CA^{2}B \quad...\quad CA^{n-1}B \quad D]$$

As we can see, $D$ matrix helps in establishing output controllability
# Observability

A [[Linear System]] is said to be observable if every state $x(t)$ can be determined from the observation of $y(t)$


![[Pasted image 20250416145916.png]]

Say we are dealing with a system with multiple outputs. Say we have $m$ outputs, and $n$ state variables. Our L matrix will be $n \times nm$ size.

Now, don't assume that the system is not observable. This is wrong, even though the [[Determinant of Matrix]] is not defined. We just need to find a $n\times n$ matrix inside of that which has rank $n$ 