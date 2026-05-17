![[Pasted image 20250514121729.png]]

When creating a filter, we have the following parameters\

- available tech
- availability of supplies (like dc voltage)
- cost
- relevant frequenices
- [[Stability]]
- physical constraints
- [[Noise]] and [[Data Signal Handling#Dynamic Range|dynamic range]]

![[Pasted image 20250523223417.png]]


# Low Pass Filter

We know that a [[RC Filter]] can act as a low pass filter. However, it attenuates all frequencies.

What we can do is use an [[OpAmp]] to amplify the input signal

![[Pasted image 20251008091345.png]]

# Bandpass Filter

The passband lies between $\omega_{1}, \omega_{2}$ 

What I can do is cascade a high pass filter, then a lower pass filter

# Notch Filter

This is also called a band-reject filter.

Here, we take a low pass and high pass filter, put them in parallel and then use an [[Feedback#Adder|adder]]

# Second [[Differential Equations#Order|Order]] Filter

#elab 
The reason we'd want higher order filter is because this allows for more roll off.

Now, to analyse the second order filter, we define the [[RLC Circuit#Q Factor|Quality Factor]]

$$Q = \frac{1}{2\zeta}$$

Using [[Frequency Response]], we get the transfer function as $$H(s) = \frac{\omega^2_{o}}{s^{2}+\frac{\omega_{o}}{Q}s+\omega_{o}^2}$$

If the $Q$ is very high, we observe a phenomenon called gain-peaking, where at the pole frequency, instead of immediately dropping, the gain has a sharp rise and fall

The generalised form is $$H(s) = \frac{\alpha s^2+\beta s+\gamma}{s^{2}+\frac{\omega_{o}}{Q}s+\omega_{o}^2}$$

- A basic low pass would only have $\gamma$ in the numerator
- A basic high pass would only have $\alpha s^2$ 
- A bandpass would have $\beta$ 
- A notch filter would have $\alpha s^{2}+\gamma$

The max $Q$ for a cascaded RC filter is 0.5. To achieve high quality factors, we can include [[Induction]].

To make a high pass filter from a given low pass filter, what we can do is just switch the resistors and capacitors.


## Sallen-Key Filter

- If we take equal components, we get $\omega_{o} = \frac{1}{RC}, Q = \frac{1}{3-K}$

![[Pasted image 20260325080007.png]]


## Butterworth

This is useful for achieving sharper transitions

## Chebyshev

1. The first type has ripples in the passband, but a very sharp transition from pass to stop
2. The second type is flat in the passband, but it has ripples in the stop band

## Roll Off Rate

The rate at which the gain changes is called the roll off rate

This is the slope of the filter's [[Response]] in the transition region between the pass-band and the stop band 








