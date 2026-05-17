
This page is dealing with [[Response]] in the frequency domain

# Analysing Frequently

By changing the [[Control System#Transfer Function|transfer function]] from $s\rightarrow j\omega$, we get to understand how the system responds to a band of frequency. We can find out the bandwidth, phase change and magnitude change.

The key point is that in doing this, we are going to neglect the transient behaviour of the system.
# Sampling

$x(t) \Longleftrightarrow x[nT_{s}]$

To get a proper sample of the [[Signals]], I should use the [[Dirac Delta Function#Impulse Train|Impulse Train]]


# More about Frequency

Time and frequency are conjugate parameters.

Stretching out a signal in time domain means squeezing in frequency domain

There is a relation which is very similar to [[Uncertainty Principle]]

$\Delta T \Delta\omega \geq c$

# Fourier of [[Dirac Delta Function]]

$\textbf{F}(\delta(t)) = \int_{-\infty}^{\infty} \delta(t) e^{-j \omega t}dt = 1$

This tells us that the Dirac Delta is formed from the sum of all frequencies.

This is very useful to understand how the [[System]] responds to a wide range of frequencies.

We can see if the system acts as a [[OpAmp with Capacitors#Low Pass Filter|low pass filter]] based on how it reacts to the Delta function

# Relation with [[Fourier Transform]]


$$Y(\omega) = F(\omega)H(\omega)$$

Above transform only holds true for [[Stability|asymptotically and marginally stable]] [[Linear System]]

Using properties of [[Complex Number]], we get the following relationships

$|Y(\omega)| = |F(\omega)||H(\omega)|$

$\angle Y(\omega) = \angle F(\omega) + \angle H(\omega)$

$H(\omega)$ is called the frequency response of the system

# Distortion-less Transmission

Transmission is said to distortion-less if the output is a multiple of the input (phase difference isn't much of an issue), similar to the condition imposed on [[Amplifier]]

$y(t) = kf(t-t_{d})$

Applying [[Fourier Transform]]

$Y(\omega) = kF(\omega)e^{-j \omega t_{d}}$

Using the above relation, we get

$|H(\omega)| = k$
$\angle H(\omega) = - \omega t_{d}$

Let's say we are sending a signal $x(t)$ into a [[System]] with frequency response as $H(\omega)$ and the output is $Ax(t-t_{d})$

$Y(\omega) = AX(\omega)e^{-j \omega t_{d}}$

$\frac{Y(\omega)}{X(\omega)} = H(\omega) = Ae^{-j \omega t_{d}}$

This tells us that the [[Phase]] shift has to be linear so that the transmission is distortion-less.

![[Pasted image 20240913111623.png]]

Looking at the a given transfer function, the max phase delay is given by

$$((\text{order of num})-(\text{order of den}))\times 90\degree$$

This can be easily verified by $$H(s)\rightarrow \lim_{\omega\rightarrow\infty} H(j\omega)$$

# Multiplication and Frequency Domain

If you multiply in one domain, you are performing [[Convolution]] of the other

Multiplication is referred to as [[Modulation]] 

Given the following functions such that

$x(t) \rightarrow X(\omega)$
$g(t) \rightarrow G(\omega)$

then

$$x(t) \cdot g(t) \rightarrow \space \frac{1}{2\pi} X(\omega) * G(\omega)$$
# Bandwidth

Referring to [[Basics of Electrical Engineering#Bandwidth|Bandwidth]]

Any limited time signal has unlimited bandwidth

Think of it like this

1) If a signal is time limited, it's like it has been multiplied by a gate function
2) The Fourier of a gate is a sinc, which has unlimited bandwidth
3) Since multiplication becomes convolution in the frequency domain, we see that the bandwidth becomes unlimited

An unlimited bandwidth isn't very useful.

Hence, we will use [[OpAmp with Capacitors#Why $3dB$?|-3dB limit]]

There are alternatives, like Usable BW, where we make sure the [[Noise|SNR]] is greater than 2.

## Cutoff Rate

This is the slope at the point where the bandwidth is defined.

It is the ability of the system to differentiate between signal and noise.
## Baseband

This means taking when the signal's band of frequencies start from almost 0 to some limit.

# Relation with [[Parseval's Theorem]]

The transfer function, input and output spectral density function (similar to [[Continuous Probability#Probability Density Function|Probability Density Function]]) are related by

$$S_{y}(f) = S_{x}(f)|H(f)|^{2}$$

# Energy in the Frequency Domain

Read: [[Signals#Signal Energy|Signal Energy]], [[Convolution#AutoCorrelation|Autocorrelation]], [[Parseval's Theorem]]

We can split the power into its DC and [[AC]] components

$$P_{DC}= \frac{1}{2\pi}\int_{0^{-}}^{0^{+}}S_{XX}d\omega$$

$$P_{AC} = \frac{1}{2\pi}(2\int_{0^{+}}^{\infty}s_{XX}d\omega)$$

# Laplace of a System

Here, we will be taking the [[Laplace Transform]] of a [[Linear System]]

The order of a system refers to the highest power of the [[Complex Number|complex variable]] in the denominator of the system's [[Control System#Transfer Function|Transfer Function]]

The [[Response]] to the derivative of an input signal can be obtained by differentiating the response of the system to the original signal

## Analysis of Second Order System

![[Pasted image 20241218162923.png]]

$$\frac{C(s)}{R(s)} = \frac{\omega_{n}^{2}}{s^{2}+ 2 \zeta\omega_{n}s + \omega^{2}}$$

The system behaviour can be determined by $\zeta$ and $\omega_{n}$, ie, this is nothing but [[Homogenous Const ODE with 2nd ODE]] , with applications from [[Damped Oscillations]]

If $0<\zeta<1$, the closed loop [[Singularity|Poles]] are complex conjugates and lie in the left hand side of the s-plane. **This is called underdamped**. The Transient Analysis is oscillatory

If $\zeta = 1$, then this is a case of critical damping. The transient response doesn't die out

If $\zeta > 1$, then this is a case of overdamping.

## Transient Analysis

Now, we will be looking at an underdamped case

$$c(t) = 1 - e^{-\zeta \omega_{n}t}(cos(\omega_{d}t) + \frac{\zeta}{\sqrt{1-\zeta^{2}}}sin(\omega_{d}t))$$
Where $\omega_{d}=\omega_{n}\sqrt{1-\zeta^{2}}$, it is called the damped natural frequency


![[Pasted image 20241218160653.png]]
### Delay time, $t_d$ 
   
The delay time is the time required for the response to reach half the final value the very first time.


   
### Rise time, $t_r$ 
   
The rise time is the time required for the response to rise from 10% to 90%, 5% to 95%, or 0% to 100% of its final value. For underdamped second order systems, the 0% to 100% rise time is normally used. For overdamped systems, the 10% to 90% rise time is commonly used.

$$t_{r} = \frac{1}{\omega_{d}}(\pi-tan^{-1}\frac{\omega_{d}}{\sigma}) = \frac{\pi - \beta}{\omega_d}$$

![[Pasted image 20241218170025.png]]

   
### Peak time, $t_p$ 
   
The peak time is the time required for the response to reach the first peak of the overshoot.

$$t_{p} = \frac{\pi}{\omega_{d}}$$
   
### Maximum overshoot, $M_p$ 
   
The maximum overshoot is the maximum peak value of the response curve measured from unity. If the final steady-state value of the response differs from unity, then it is common to use the maximum percent overshoot. It is defined by



$$Overshoot = \frac{c({t_{p}}) - c(\infty) }{c(\infty)}$$
$$M_{p} = e^{-\frac{\zeta\pi}{\sqrt{1-\zeta^{2}}}}$$


If the input isn't unity, normalise the maximum overshoot by the final valu
### Settling time, $t_s$

The settling time is the time required for the response curve to reach and stay within a range about the final value of size specified by absolute percentage of the final value (usually 2% or 5%). The settling time is related to the largest time constant of the control system.

The curves $1 \pm e^{-\zeta \omega_{n}t}/\sqrt{1-\zeta^{2}}$ will always envelope the transient response

As the time constant is $T=\frac{1}{\zeta \omega_{n}}$, 

- For 2% criteria, $t_{s} = 4T = \frac{4}{\zeta \omega_n}$
- For 5% criteria, $t_{s}= 2T = \frac{2}{\zeta\omega_n}$






#caveat 
The maximum overshoot and the rise time conflict with each other. In other words, both the maximum overshoot and the rise time cannot be made smaller simultaneously. If one of them is made smaller, the other necessarily becomes larger.

# [[Stability]] and the S-Plane

![[Pasted image 20241218171521.png]]

To accommodate for the oscillations, we aren't working with just the complete left side of the s-plane 

# Analysis Using Coefficients

Given a system whose transfer function is  $$M(s) = \frac{\omega_{n}^{2}}{s^{2}+2\zeta\omega_{n}s + \omega_{n}^{2}}$$

Replacing $s\rightarrow j\omega$ and then normalising the numerator

$$M(j\omega) = \frac{1}{(1-u^{2})+ j2\zeta u}$$where $u = \frac{\omega}{\omega_{n}}$, ie, the ratio of input frequency and natural frequency.

By using [[Complex Number]]'s tools, we get

$$|M| = \frac{1}{\sqrt{(1-u^{2})^{2} + (2\zeta u)^{2}}}\space, \space \angle M = -\arctan(\frac{2\zeta u}{1-u^{2}})$$

## Resonant Frequency

The frequency at which $|M|$ is highest is called the resonant frequency.

$$\omega_{r}= \omega_{n}\sqrt{1-2\zeta^{2}}$$
$$M_{r}= \frac{1}{2\zeta\sqrt{1-\zeta^{2}}}$$
$$\phi_{r}= -\arctan (\frac{\sqrt{1-2\zeta^2}}{\zeta})$$
$$\omega_{b}= \omega_{n}[(1-2\zeta^2)+\sqrt{2-4\zeta^2+4\zeta^4}]^{\frac{1}{2}}$$


