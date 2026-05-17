[[Feedback#Common Circuits|Common Circuits]] seen previously have the output constant with respect to frequency.

However, real circuits are not independent of frequency, there is always a phase delay.

This is especially noticeable at high frequency.

To model this delay, we will introduce a [[Capacitance|Capacitor]] /[[Induction]]. These induce a delay due to the fact that they store energy.

#caveat 
The reason why inductors aren't seen here despite similar function to capacitors is that they are physically quite large and incur a lot of [[power]] losses, hence capacitors are preferred.

# Bodé Plot

These graphs represent the gain/f and phase/f of a given circuit




The [[Basics of Electrical Engineering#Banwidth|Bandwidth]] of the above plot is defined as the range of the frequencies that undergo constant gain, and then $3dB$ above and beyond the given range

## Why $3dB$?
#elab 

$3dB$ frequency refers to the frequency at which the circuit attenuates the input signal by $3dB$, ie, 50% loss

Furthermore, the term **$3dB$ frequency** refers to the frequency where the voltage gain is $\frac{1}{\sqrt{2}}$ of the max voltage gain, or in other terms, the frequency when 
$$\text{gain}=\frac {1}{\sqrt{2}}\frac{V_{o}}{V_{i}}|_{\omega = optimal}$$ 

This is used to define the [[Basics of Electrical Engineering#Bandwidth|Bandwidth]] 

## Additional Terms

**1 decade = change in frequency by 10

**1 octave = change in frequency by 2**



# STC

STC or Single Time Constant Circuit is a network that can be reduced to one R and one C.

# Transfer Function

Reroute to [[Control System#Transfer Function|Transfer Function]]


$\mathcal{H}(\omega) = \frac{V_{o}(\omega)}{V_{i}(\omega)}$ is called the transfer function.

The easiest way to represent the transfer function is as $$\frac{Z_{output}}{Z_{input}}$$

where $Z$ is the impedance of the given part of the circuit

Now to find the magnitude response and phase response as the frequency changes is quite simple

Using [[Complex Number]], we can change $\omega \rightarrow e^{j \omega}$

Now, if we find the modulus of the expression, we can find the magnitude response, ie, $\sqrt{(Im{\mathcal{H}(e^{j \omega})})^{2}+ (Re{\mathcal{H}(e^{j \omega})})^2}$

For the phase response, we simply do the following operation $tan^{-1}(\frac{Im{\mathcal{H}(e^{j \omega})}}{Re{\mathcal{H}(e^{j \omega})}})$

To calculate the DC gain, simply set $\omega$ to $\mathcal{0}$ 

To calculate the $3dB$ frequency, find when the gain is max, and then find the frequency when the gain is $\frac{1}{\sqrt 2}$ of max

**Remember to take negative sign for $Z_{in}$ if it is connected to inverting terminal**

## Why is $\mathcal{j}$ present?
#elab 

In a capacitor, the current leads the voltage, so to mathematically represent this, we add j, which shows the phase difference between the voltage and the current, as seen from the [[Phase#Phasor|phasor representation]]

## Transfer Function Involving [[Feedback]]

![[Pasted image 20241118112326.png]]

![[Pasted image 20241118112401.png]]
![[Pasted image 20241118112419.png]]

# Differentiator

![[Pasted image 20240229123940.png]]

$V_{o}(t) = -RC \space \frac{dv_{i}(t)}{dt}$

Gain = $- \frac{R}{X_{C}} = -j \omega RC$

We see that the gain is proportional to the frequency of the signal sent

We also see that the noise is magnified. To avoid this, a resistor is added in series with the capacitor


# Integrator

![[Pasted image 20250803123212.png]]
#caveat
It's important to note that integration/differentiation by itself isn't helpful, it's the how the circuit responds to different frequencies which is much more helpful.

## Why is a [[Phase#Phase|Phase]] difference seen?
#elab 
Phase difference is seen cos the input is applied at the inverting terminal, which adds a phase difference of 180$\degree$.

As we are dealing with sinusoidal functions, upon differentiating/integrating, another phase difference of 90$\degree$ is added/subtracted, giving us the above relation.


## Why is phase shift seen at all?

The [[System]] needs time to determine the output, and this depends on the frequency of the signal.


# Low Pass [[Filter]]

![[Pasted image 20250803123232.png]]

This is akin to a [[Basic Circuits#Voltage Divider|Voltage Divider]]

We can find the transfer function

$\mathcal{H}(\omega) = \frac{V_{o}}{V_{i}} = \frac{X_{C}}{R + X_{C}} = \frac{1}{1+j\omega RC}$ 

Thus we see that at high frequencies, the circuit's response is worse than the response at low frequencies.

Cutoff frequency = $\frac{1}{RC}$


# High Pass Filter
![[Pasted image 20240327221859.png]]

Using the same logic as above, we obtain the following transfer function

$\mathcal{H}(\omega) = \frac{j\omega RC}{1+j\omega RC}$

# Bandpass Filter

If we cascade 2 filters, one at high frequency and the other at low frequency, we will create a band of frequencies that are passed by the opamps

# Interaction with Square Wave
#elab 
As seen from [[Fourier Analysis]], a square wave can be written as $\Sigma_{n=0}^{\infty} \frac{1}{2n+1}sin((2n+1)\omega t)$  

## On passing through a [[OpAmp with Capacitors#Differentiator|Differentiator]]

When a square wave is passed into a differentiator, graphically, we expect to see a 0 everywhere, and then a spike when the polarity is changed.

The Fourier analysis of the spike is $\omega \space\Sigma_{n=0}^{\infty} cos((2n+1) \omega t)$ 

This is inline with a differentiator's role as a high pass filter, where the output/input relationship of the higher frequency signals are more than the amplitudes of the lower frequency signals

## On passing through a [[OpAmp with Capacitors#Integrator|Integrator]]

When a square wave is passed through an integrator, graphically, we expect to see a triangle wave, as for the positive part of the square wave, the area under the curve is a linearly increasing function uptil the polarity change, after which, we see a linearly decreasing fucntion.

Upon integrating the Fourier expression for the square wave, we obtain $\frac{1}{\omega} \space\Sigma_{n=0}^{\infty} \frac{1}{(2n+1)^{2}}cos{(2n+1)\omega t}$
which is the expression for a triangle wave.

The role of the integrator as a low pass filter is highlighted here, as the higher frequency signals once integrated have a smaller amplitude than the lower frequency signals.