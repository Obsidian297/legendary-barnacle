While making [[Digital Circuit]], we want to keep the system as efficient as possible. We can do this by using techniques like [[Pipelining]]

However, one large issue is that the amount of data coming in the system won't be equal all the time. Sometimes, we will be having large amounts of data, sometimes, we will be having no data.

An initial solution would be something like [[Register]]s. However, this solution fails in cases when we have no data coming in - here, the shift registers would just be shifting nothing going on.

# Modelling a Queue

"Customers" arrive seeking service. Using [[Statistics]], we can model their arrival rate.

We can service the users using "first come, first serve" or "least service time first" policy.

We can have multiple service stations.

While modelling the queue, we are interested in the following properties:
- Average time spent waiting in queue
- Average population of waiting customers 
	- This could be replaced by probability that the queue has exceeded some limit
- Number of service stations required to manage a given arrival rate
- Utilisation factor of resources 

## Kendall's Notation

Queues are often labelled using Kendall's, where 3 letters are used

1. First letter describes the arrival process
	1. The letter D is used for deterministic, M is for Markovian, G is for general
2. Second letter describes the service process
3. Third letter tells us the number of service stations
4. If the queue time is finite, its size is given as the fourth letter

For example, an M/M/1 queue describes a queue where
1. The arrival statistics are Markovian
2. The service statistics are Markovian
3. There is 1 serve station

## [[Mathematical Modelling]] 

- Consider a queue in which customers arrive, get serviced and then leave
- The departures need not be in the same sequence as the arrivals 
- We will represent the cumulative number of arrivals upto time T as Arr(t) and the cumulative number of departures upto time T as Dep(t)
- The number of customers in the system at any time would be Arr(t) - Dep(t)
- The average arrival rate over an interval is $\bar{A}(t) = \frac{Arr(t)}{t}$ 
- The steady state arrival rate is $\lambda = \lim_{ t \to \infty } \frac{Arr(t)}{t}$
- The steady state departure rate is $\mu = \lim_{ t \to \infty } \frac{Dep(t)}{t}$

![[Pasted image 20260211025843.png]]
If we take the vertical difference between the two curves, we get the population of the queue.

If we take the horizontal difference of the same index, we get the [[PETM|Residence Time]] of that particular index.

To get the total population, we do one of the following:
1. Sum up all of the residence timings
2. Integrate the vertical difference between the two curves

After some mathematical manipulation, we get Little's Theorem

$$\bar{N} = \lambda \bar{T}$$

Where 
- $\bar{N}$ is the average population in the system
- $\lambda$ is the steady state arrival rate
- $\bar{T}$ is the mean residence time

## Exponential Markovian Problem

This tells us the probability that a particular entry showing up is dependent on the time.

After some math involving [[Expectation]], we get that the average time is $\frac{1}{\lambda}$

This allows us to understand the problem from a discrete problem to something equivalent to [[Flow]]

### Breaking down the M/M/1 Queue

We will understand the queue with the help of an [[FSM]]-like diagram

We will model the states labelled by the current number of items in the queue.

In steady state, the net arrival rate is equal to the net departure rate for all states.

$$\lambda p_{i} = \mu p_{i+1}$$

Let's look at the first iteration

$$\lambda p_{0} = \mu p_{1}$$

Let $\rho = \frac{\lambda}{\mu} \to p_{1} = \rho p_{0}$

Applying this recursively, we get $p_{i} = \rho^{i}p_{0}$

We can observe that the idling probability is $p_{0}$

This means that $p_{0} = 1-\rho$

Using the infinite GP sum, we get $p_{0} = 1-\frac{\lambda}{\mu}$

While designing a system, we will assume an infinite length queue, and see till what point the queue stays full a certain percent of time. This is called the tail probability

While calculating the tail probability, we will see the probability that there are more than K items, which comes out to $\rho^{(k+1)}$

A small $\rho$ means an overdesigned system, meaning that the mean departure time is much more than the mean arrival time

Now, to find the mean population, we get $$\bar{N} = \frac{\rho}{1-\rho}$$

**We will design for a departure rate**

Through Little's Law, we see the compromise between resource utilisation efficiency and wait times.

## Finite Queue Length of length K

The major difference here is that the last state has only two arrows point to it

$$p_{0} = \frac{1-\rho}{1-\rho^{K+1}}$$
$$p_{n} = \frac{\rho^{n}-\rho^{n+1}}{1-\rho^{K+1}}$$

If $\rho$ tends to 1, all probabilities are the same and have the value $\frac{1}{K+1}$

From this, we get the long term steady state population equal to $$\bar{N} = \frac{\rho}{1-\rho}-\frac{(K+1)\rho^{K+1}}{1-\rho^{K+1}}$$

If $\rho$ = 1, then the long term steady state population is $\frac{K}{2}$

# Buffered Data Transfer

Here, a system A feeds the buffer a new input at a rate of $\lambda$, and the buffer feeds to a system B at a rate of $\mu$

The departure rate needs to be quite a fair bit greater than the arrival rate so that statistical anomalies are taken into account.

