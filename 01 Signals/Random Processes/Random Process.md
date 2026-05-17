Here, we'll be taking a look at [[Probability]], specifically [[Random Variable Space]],  and how they relate to [[Signals]] and [[System]]. We will also be discussing about [[Noise]] 

# Sample Function

Here, we have taken a sample of a function, and then mapped it to time/space.

We will now index it, usually with time.

Taking multiple functions' indexes at the same time, that forms a set of values the function could take at that particular time. This is called a random process. 

A collection of samples is called ensemble.

Random process is written as $x(\lambda, t)$

where

- $\lambda$ is the random variable
- $t$ is what we are using to index the random process.
## Determinism

This refers to how we if we have the sample of the random process, whether or not we could have a function to describe the process.

This may sound like a #paradox , but consider the case where we have a sin wave whose frequency varies. We can only know the final value after we sample it.

An example of a non deterministic random process is noise.

# Types of Random Processes

The types of random processes are simply the types of probability 

1) [[Continuous Probability]]
2) [[Discrete Probability]]

# Multivariable Random Processes

Two random variables are statistically [[Conditional Probability#Independent Events|independent]] iff their joint PDFs satisfy the following relation
$$p_{xy}(u,v) = p_{x}(u)p_{y}(v)$$
Intuitively, this tells us that two random variables are independent if samples of one random variable imparts no info about the other random variable
# [[Expectation]]

$$\bar{x}(t) = E[x(\lambda,t)] = \int_{-\infty}^{\infty} xf_{x}(x,t)dx$$
## Variance

$$\sigma_{x}^{2}= E[x^{2}] - \mu_{x}^{2}$$
## Covariance

$$\gamma_{xy} = \phi_{xy} - \mu_{x}\mu_{y}$$
# Averaging Random Process

There are two types of averaging

- Moving average (standard averaging procedure)
- Ensemble average (averaging over the same index)

## Ergodicity

This allows us to estimate the mean using any realisation on the ensemble.


$$avg(moving) = avg(ensemble)$$
This holds tru for ergodic functions over a sufficiently long time frame.

$$R_{xx}(t_{1},t_{2}) = \int_{-\infty}^{\infty}\int_{-\infty}^{\infty} x_{1}x_{2}\space f_{x}(x_{1}, x_{2}, t_{1}, t_{2})dx_{1}dx_{2}$$

# Stationary Process

A random process is said to be stationary if its statistical properties don't change with time

Or in other words

$$E[x(t)] = \bar{X} = const$$

## Wide Sense Stationary

Here, [[Expectation]] and [[Convolution#AutoCorrelation|autocorrelation]] are time invariant

Autocorrelation becoming time-invariant means 

$$\phi_{xx}(nm) = \phi_{xx}(n-m, n) = \phi_{xx}(m)$$

The difference depends on the difference of time of samples

This is analogous to [[Linear System#Incrementally Linear System|Incrementally Linear System]]

If the random processes involve [[Complex Number]], we will take the conjugate of the second term

An estimate $\hat{\theta}$ of a statistical parameter $\theta$ is unbiased if $E[\hat{\theta}] = \theta$ 

An estimate $\hat{\theta}$ of a statistical parameter $\theta$ is minimum variance if $E[(\theta - \hat{\theta})^{2}] \leq E[(\theta - \tilde{\theta})^2]$ for any other unbiased estimate $\tilde{\theta}$ 

Unbiased estimator = $\frac{1}{L-1}\Sigma_{k=0}^{L-1}\space (x_{k} - \hat{\mu_k})^2$

# Frequency Content of Stationary Random [[Signals]]

We cannot take the [[Fourier Transform]] of an infinite length sequence. It is infinite length since the statistics never change for all time, and therefore must be infinite length.

Since we deal with discrete signals, we'll be talking about the [[DTFT]]

## Power Spectral Density

We don't have an equivalent for [[Z Transform]] or [[Laplace Transform]], what we can do is take the mod square of the average of the [[FFT]] of the ensemble, improving [[Noise|SNR]]


$$S_{X} = |FFT|^{2}$$


This is a very applicable 
$$FT(R_{xx}(\tau))$$
We can compute the DTFT of the autocorrelation

$$DTFT[\phi_{xx}[m]] = \frac{1}{L}|X(e^{j\omega}) |^{2}$$



When we find the power spectral density of [[Linear System#White Noise|white noise]], we get it as $\sigma_{x}^{2}$

## Estimating Power Spectral Density

In practise, we use DFT 

We will take a small section of the signal (applying a window function) and then taking DFT of samples in that window at frequency $\omega = \frac{2\pi k}{L}$, where $k$ is the index, $L$ is the length

Using a faster sampling rate doesn't present us with extra information.

What we can do is add more samples, by increasing the length of the window. However, this increases our variance.

The best way to move forward is to break the random process into small individual sections, take DFTs of certain windows and average those PSDs

# Applying [[Filter]]

Let's take the [[Response]] of a random process and a filter, and then taking the autocorrelation of that

$$\phi_{YY}[m] = \phi_{XX}[i]*\hat\phi_{hh}[m]$$
On taking the [[Fourier Transform]], we get

$$P_{Y} = P_{X}|H |^{2}$$

Where
- $P$ is the power spectral density
- $_X$ is the input random process
- $_Y$ is the output random process
- $H$ is the filter's impulse response

# Complex Random Variables

Incorporating [[Complex Number]], we can have complex random variables

$X = X_{R}+jX_{I}$

When we take the [[Expectation]], we get

$$E[X] = E[X_{R}]+jE[X_{I}]$$

Complex random variables are said to follow [[Orthogonality]] if 

$$E[XY^{*}] = 0$$

# Correlation Matrix

[[Parseval's Theorem#Relation with Signals|Taking signals as random variables]], we get

$$R_{X}= E[XX^{H}]$$

Where we are taking the [[Dot Product]]

$R_{X}$ is called the Correlation Matrix, and it is [[Hermitian]]. It is also [[Eigenvector Equivalence#Positive Definiteness|non negative definite]]

# Linear Estimator
 

One estimate that we can take for [[Random Process]] is the LMS

Having a similar approach as in [[Linear Regression]], we will find the partial derivative wrt x

$\hat{x}_{opt} = \mu_{x} \rightarrow E[(x-\hat{x})^{2}] = \sigma_{x}^{2}$

This tells us that the variance of a random variable measures its power

The optimal estimator will have error be $\sigma_{x}^{2}-\sigma_{\hat{x}}^{2}$ or $E[X/Y]$

What is simpler is to use a linear estimator

$$h(y) = Hy + b$$
This is not optimal in every scenario, but it is optimal for jointly Gaussian RVs

We use the following assumptions

- X,Y are zero-mean
- We want $E[\underbrace{x-\hat{x}}_{e}] = 0$, ie, $E[x] = 0 = E[\hat{x}]$

Given that we have zero mean, $b = 0$

# Properties of Autocorrelation

1. **Even function**: $RX(τ)=RX(−τ)R_X(\tau) = R_X(-\tau)RX​(τ)=RX​(−τ)$
    
2. **Maximum at zero**: $RX(0)≥RX(τ)R_X(0) \ge R_X(\tau)RX​(0)≥RX​(τ) \forall τ$
    
3. **Non-negative definite**: its Fourier Transform (the Power Spectral Density) is always ≥ 0



