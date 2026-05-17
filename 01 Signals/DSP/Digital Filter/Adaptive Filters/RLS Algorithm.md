RLS, or [[Recursion|recursive]] Least Squares, is an [[Adaptive Filter]] that solves the [[Weiner Equation]] directly rather than estimating it like [[LMS Algorithm]]

$$\textbf{w} = R_{X}^{-1}r_{dx}$$

Challenges of RLS are that

- Poor or no estimate of $R_{X}, r_{dx}$
- New data, means that the [[Random Process#Correlation Matrix|correlation matrix]] gets updated all the time
- Non stationary data
- We would have to [[Inverse of Matrix]] $R_{X}$ each time

Essentially, RLS will initially have a bad estimate, but then shift to the optimal [[Filter]] at each time step based on the samples seen so far

We will be minimising the actual error $E[n] = \Sigma_{i=0}^{n}e^{2}[i]$ 

We also have a different definition of $R_{x}$ here,

$$R_{X} = \Sigma_{i=0}^{n}x[i]x^{T}[i]$$

The key differences of this from what we saw in [[LMS Algorithm]] is that

- We aren't dividing by the number of samples
- It is a function of $n$ and over time, it will approach the [[Convolution#AutoCorrelation|autocorrelation]]

In fact, what we are using right now is called the data autocorrelation, which doesn't divide by the number of samples. This is used all over signal processing

# Computation

Given that we have solved $$\textbf{w}[n-1] = R_{X}^{-1}[n-1]r_{dx}[n-1]$$
we can find an efficient solution to $$\textbf{w}[n] = R_{X}^{-1}[n]r_{dx}[n]$$

The necessary steps are as follows

- Recursive update of $r_{dx}[n-1]$ using $d[n], x[n]$
- Recursive update of $R_{X}[n-1]$ using $x[n]$
- Recursive update of the inverse matrix

We will also define a growing window with the weighted error, which will act as our [[Linear Regression#Error Minimisation|error function]]

$$E[n] = \Sigma_{i=0}^{n}\zeta[n,i]e_{n}^{2}[i]$$
$$e_{n}[i] = d[i] - \textbf{w}^{T}X[i]$$
The window $\zeta[n,i]$ acts as a forgetting window, keeping sure that we are using the most upto date weights when evaluating the error

We will be using exponential weighting for our window

$$\zeta[n,i] = \lambda^{n-i}, 0<\lambda\leq1$$

We will define the following data autocorrelations and the recursive definitions

$$r_{dx}[n] = \Sigma_{i=0}^{n} \lambda^{n-i} x[i]d[i]$$

$$r_{dx}[n] = \lambda r_{dx}[n-1] + x[n]d[n]$$

$$R_{X}[n] = \Sigma_{i=0}^{n}\lambda^{n-i}x[i]x^{T}[i]$$
$$R_{X}[n] = \lambda R_{X}[n-1] + x[n]x^{T}[n]$$


Note that we are not normalising on purpose

Using [[Inverse of Matrix]], we will use the following relation

![[Pasted image 20250331034251.png]]

Let $A = \lambda R_{X}[n-1]$ and $u,v = X[n]$, as well clearing notation by setting $P[n] = R_{X}^{-1}[n]$ then we get

![[Pasted image 20250331034707.png]]

$$g[n] = P[n]x[n]$$

Where $g[n]$ is the gain vector

Putting all of this together, we get

![[Pasted image 20250331035205.png]]

With a [[Big O]] of $n^{2}$

# RLS Practicalities

There are two types of errors

- Apriori error, which is calculated by [[LMS Algorithm]]
$$\alpha[n] = d[n] - \textbf{w}^{T}[n-1]x[n]$$
- Aposteriori $$e[n] = d[n] - \textbf{w}^{T}[n]x[n]$$
$$e[n] < \alpha[n]$$

## Choosing $\lambda$

We have to choose $\lambda$ close to 1 so that $R \rightarrow \infty$ so that $P\rightarrow 0$, which means the weights are updating slowly

We can let $R_{X}[0] = \delta I$

This means that as the recursion process continues, this initial guess' effect on the valu of $R[n]$ will become 0

# Comparing with other algorithms

This will reach the optimal weights instantly as it deals with the data available

![[Pasted image 20250331040353.png]]

# [[MatLab]] Implementation

Due to round-off errors, it is very likely that the matrix no longer becomes [[Eigenvector Equivalence#Positive Definiteness|positive definite]], which can cause the matrix to explode

Using [[Hermitian]]'s properties, we arrive at the following

![[Pasted image 20250331041146.png]]

Which allows us to say that there is some unitary matrix $Q$ such that $$A=BQ$$



