This algorithm's goal is to solve the [[Weiner Equation]] using [[Linear Regression#Gradient Descent|Gradient Descent]]

Practically, it's asking how we can obtain $R_{X}, R_{dy}$

LMS' main gimmick is that it implements one step of gradient descent every time 

We know that $\textbf{w}_{l+1} = \textbf{w}_{l}+\mu E[e[n]x[n]]$

Estimating the error term, we can make a ballsy guess and go for 

$\hat{E}[e[n]x[n]] = e[n]x[n]$

This gives us

$$\textbf{w}[n+1] = \textbf{w}[n] + \mu e[n]x[n]$$

While this may seem ineffective, due to the nature of [[Random Process]], what happens is that with each successive sample, it takes adds a small amount of adjustment, which over time and with a small enough $\mu$, allows it to average out the values


#elab 
It's important to note that it's not actual averaging, it's more of the concept of averaging. Each new iteration of weights depends on the previous iteration, which means that proving [[Convergence]] is not easy

LMS works on the following 3 steps

- Find the output equation
- Find the error equation
- Update the output equation based on the error equation

Convergence will only happen if $0<\mu<\frac{2}{\lambda_{max}}$

![[Pasted image 20250331002125.png]]

There's a tradeoff, a smaller $\mu$ means less error, but it means that the filter will take more time

There's another tradeoff, a larger $R_X$, ie a larger model of the system, it would means that the error would decrease faster. However, $\sigma_{v}^{2}$ would decrease as the prediction is better

![[Pasted image 20250331002315.png]]

# Misadjustment

$$M = \frac{EMSE}{e_{min}} = \frac{\mu \Sigma\lambda_k}{2-\mu \Sigma\lambda_k}$$

If $\mu$ is small enough, this reduces to $M = \frac{1}{2}\mu\Sigma \lambda_{k}$

If we choose $\mu = \beta \frac{2}{\Sigma \lambda_{k}}$, then $M = \beta$

# nLMS Algorithm

Given that the [[LMS Algorithm]], we see that [[Convergence]] is dependent on the [[Eigenvector|eigenvalues]] of the [[Random Process#Correlation Matrix|correlation matrix]].

However, for non-stationary inputs, we'd want the convergence to occur faster and be computationally less intense.

The underlying assumption through our LMS Algo was that we have all the data of $R_{X}$, but we actually haven't computed the matrix at all.

Given this constraint, we need a way to choose $\mu$ that doesn't involve $R_{X}$ at all 

Given that $\lambda_{max}<Tr[{R_{X}}] < \Sigma_{k=0}^{P} E[x^{2}(n-k)] \approx X^{T}[n]X[n]$

This gives us that 

$$0 <\mu<\frac{2}{X^{T}[n]X[n] + \epsilon}$$

The epsilon is there so that we aren't dividing by 0

We will now make $\mu$ a function of the samples we have taken, giving us

$$\mu[n] = \frac{\beta}{X^{T}[n]X[n] + \epsilon}$$
Where $0<\beta<2$

Inserting into [[Weiner Equation]], we get

$$\textbf{w}[n+1] = \textbf{w}[n] + \beta\frac{x[n]}{|x[n]|^{2}}e[n]$$
This new normalisation factor affects the magnitude of the step, but not the direction. This means that it is able to handle large values of $x$, for example, those samples with a lot of [[Noise]].

Another massive pro of using nLMS algo is that $\mu$ will only depend on the size of $R_X$ at that particular time, which is great for #application  like speech processing.

When implementing this in [[Embedded System]], we can simply use [[Register|logical right shift]], which will save computation time on dividing by the norm

## Further Approximation

Why divide in the first step? We can convert that into multiplication

Let's say that $|x[n]|^{2} = 2^{exp}$

Which mans that $\frac{1}{|x[n]|^{2}} = 2^{-exp}$

Let's approximate the error term AS WELL

$e[n] = 2^{exp_{e}}$

AND $\beta$ too

$\beta = 2^{-b}$

This updates the step size to be

$$\textbf{w}[n+1] = \textbf{w}[n] +sign(e) 2^{exp_{e}-b-exp} x[n]$$
This is computationally easier to implement and performs very similar to nLMS algo

# Variable LMS

For a stationary process, we go for variable step size, which has many advantages, such as faster [[Response]], faster convergence, eliminating [[Echo]] and [[Feedback]], which is highly useful for [[ANC]]

$$\mu[n] = \max[{\frac{1}{c_{1}+c_{2}n}, \mu_{min}}]$$

For non stationary signals, we can go for a two filter approach. One filter will be frozen, and the other is adaptive. If the average of the adaptive filter is lower than the fixed filter, the the weights are copied to the fixed filter. The system output is from the fixed filter and it is somewhat immune to divergence due to the noise bursts on the desired signals.

Another approach is the instantaneous [[Gradient]] approach, where we can increase $\mu$ if the sign is the same for some successive updates, or decrease it if the sign changes for some successive updates. The interesting thing about this filter is that it has $\mu$ as a vector, which customised weights for each dimension.

Yet another approach is to add the difference between the previous two readings multiplied by a constant. This leads to convergence. Its biggest advantage is that it allows for a greater range of $\mu$ values

$$0 < \mu < \frac{2(1+\alpha)}{\lambda_{max}}$$

Where $\alpha$ is the coefficient that multiplies into the difference of the previous two readings

# Effect of DC
#practical 

Here, using [[Capacitance]] to block DC allows the system to ignore the effects of DC.

However, over time, DC biasing occurs, causing the weights to gradually become more inaccurate. Over time, the weights will saturate, the error becomes massive and the weights are quickly readjusted to a more accurate value. This process repeats over a cycle.

A way to fix this by using the Leaky LMS algorithm, where

$$\textbf{w}[n+1] = (1-\mu\gamma)\textbf{w}[n] + \mu e[n]x[n]$$
 Where $\mu\gamma = 2^{-k}$

$$0<\mu<\frac{2}{\lambda_{max}+\gamma}$$

and 

$$\textbf{w} = (R_{X}+\gamma I)^{-1}r_{dx}$$

In this process, the large eigenvalues are minimally effected, and the small eigenvalues approach $\gamma$

# Frequency Domain [[Adaptive Filter]]

Using [[FFT]], this has many unique advantages

- Adaptation speed is fast, since the [[Filter]] length is only 1
- $\mu_{k}$ can be chosen for each frequency band

However, it comes with a massive downside, that being that circular [[convolution]] takes place. 

#elab 
Circular convolution is bad because, if we have an $n$ input vector, and we take the circular convolution, we end up with a $2n-1$ output vector. This means that using $n$ length data [[Bus]], the outputs start laying over one another, causing massive distortion

To overcome this, we can 0 padding, adjust for $2n$ length output

However, this caused the output to be $3n$

There is [[Computer Architecture]] available that fixes this so that the output is the correct size, however, this problem is usually just let be

We can use windows to help filter the output correctly

- Window of $N$ samples of $x[n]$
- Zero pad to length $2n$
- When computing the filtered output, we can overlap and add with the previous output block
- We can advance the input frame b $N/2$
- Repeat

# FxLMS Algorithm

#Sources https://www.geocities.ws/ranjit_raphael/FXLMS.html

