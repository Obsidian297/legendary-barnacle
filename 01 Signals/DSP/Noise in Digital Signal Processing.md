When handling [[Noise]] in [[Digital Signal Processing]], we use correlation.

Refer to [[Random Process]] and [[Central Limit Theorem]]

# Correlation

Correlation is [[Convolution]], but the second signal is flipped

This is useful in picking out [[Signals]] in a given signal.

# Handling Noise

Let's take a look at a common [[Instrumentation]] problem, the sensor produces noise on top of the reading.

To analyse further, we make the following assumptions:

- The noise is [[Error Function|Gaussian]]
	- This is a very good assumption due to [[Central Limit Theorem]]
- The noise is uncorrelated

Now, I will take the estimate by multiplying various $\underbrace{y}_{\text{actual reading}} - \underbrace{h}_{\text{noise}}$

This gives me the likelihood function: $$P(\bar{y}, h) = \left( \frac{1}{2\pi \sigma} \right)^\left( \frac{N}{2} \right)\exp(-\frac{1}{2\sigma^{2}} \Sigma[y(k)-h]^2)$$

Now, taking the log, I get the log likelihood function

$$-\frac{N}{2}\log(2\pi \sigma^2)-\frac{1}{2\sigma^2}\Sigma[y(k)-h]^2$$

To minimise the error, we just need to take the derivative 

This is actually quite similar to [[Weiner Equation]]

Now, the difference from that equation is that we have no idea what the noise is.

Because of that, the best we can do is take the [[Expectation]]

The variance is $\frac{\sigma^2}{N}$

Ideally, we want infinite samples, but it's not feasible.

By doing math, it turns out that we only need 61 random measurements to get 99.99% likelihood that the actual value lies in $-\frac{\sigma}{2}\rightarrow \frac{\sigma}{2}$

