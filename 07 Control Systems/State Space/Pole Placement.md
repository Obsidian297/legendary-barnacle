This deals with [[Controller]] design in [[State Space]]

Here, we care about the dominant closed looped [[Singularity|poles]]

The $A$ matrix needs to change so that $u = -Kx$

However, there is a cost associated with placing all closed loop poles, since placing all the closed loop poles requires successful measurements of all state variables or else requires the inclusion of a state observer in the system

The requirement is that the system satisfy state [[Controllability]], ie

- Any change can occur in the input variables
- Any change occurs in finite amount of time

This changes the state equation into

$$\dot{X} = (A-Bk)X$$
It is possible to shift the poles from any initial position to any other set of values

The solution of the state equation is given by $X(t) = e^{(A-BK)t}X(0)$

As the input is 0, the output should tend to 0 as $t\rightarrow\infty$

The [[Eigenvector|eigenvalues]] of the matrix $A-BK$ are called the regulator poles. 

As seen from [[Stability]], if we want the output to die down quickly, we need the poles to on LHS

$$rank[B \quad AB \quad ... \quad A^{n-1}B] = q \ge n$$

It will be shown that if the pair [A,B] is controllable

$$[sI - A + BK] = 0$$
# Ackermann's Formula
![[Pasted image 20250417105108.png]]
![[Pasted image 20250418121556.png]]

Ackerman's formula is preferred as it directly computes the values
# Pole Placement with Observation

In the pole placement approach to the design of control systems, it is assumed that all state variables are available for [[Feedback]]

However, this is often not the case.

We must estimate how many state variables are unavailable for feedback.

An observer that estimates fewer than n state variables is called the reduced state observer

We'll be using the estimate of the state variables

[[Eigenvector|eigenvalues]] of the $A-LC$ matrix will give the necessary points

The K, L matrices can be designed independently to form an observed state feedback system

$$\underbrace{|sI - A+ BK|}_{\text{eigenvalues of state observer}} \space \underbrace{|sI-(A-LC)|}_{\text{eigenvalues of observer}} = 0$$

# State Observer

![[Pasted image 20250419023843.png]]

Check observability first