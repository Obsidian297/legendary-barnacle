
# Nyquist Rate
A value in hertz equal to twice the highest frequency of a given function or signal, referring to the **[[Frequency Response#Sampling|Sampling]] frequency**

It allows the signal to be quantized appropriately, otherwise, the sampled signal could represent a different signal from reality.

The spectrum will always repeat at $f_{S}$

## Discrete Periodic Signals
#caveat 
Since the sampling only occurs at integers, this means that if we have $cos[n]$, this will not be a periodic wave since the samples don't match.

However, $cos[2 \pi n]$ is a periodic function in a discrete system

## Sampling Rate for Squared Functions

Nyquist Rate of a function can be found out by taking the [[Fourier Transform]].

If we have a the square of that function, that means that function is undergoing [[Convolution]] with itself. This means that the bandwidth has doubled

## Non Linear Outputs

The sampling rate for a system that outputs $n^{th}$ power of the input, the sampling rate needs to be $n$ times the Nyquist

## Sampling rate for [[Basics of Electrical Engineering#Bandwidth|Bandpass]] [[Signals]]

To sample a bandpass signal, we use the following

$$f_{s}=2(f_{H}-f_{L})$$
Here, we [[Frequency Response#Baseband|baseband]] the signal down by using [[Fourier Transform#Properties|properties of Fourier Transform]]






# Bit Rate

Samples are taken at the Nyquist rate, however, [[Bits]] need not be at the same rate.

As each sample contains data, that data is converted into $n$ bits

Hence, the bit rate is $n * Nyquist$ $kSa/s$ 

The [[Basics of Electrical Engineering#Bandwidth|Bandwidth]] is $\frac{Bit \space Rate}{2} Hz$ 

#elab Why is Bandwidth half of Bit Rate?

In pulse code modulation (PCM), the bandwidth is half of the transmission rate because each sample in the PCM signal is represented by a binary code, which can only have two values (0 or 1). This means that the signal can only transmit half of the information as compared to an analog signal with a continuous range of values.  
  
#caveat 
The change in units is extremely extremely important

Bit rate is a purely digital phenomenon, Hz is in the physical domain

## Time Division Multiplexity

If multiple signals, say $n$ signals, are inserted into the [[ADC]], multiply the sampling frequency by $n$

These samplings happen one after the other, not all at once

# Conversion Rate

Conversion Time = $\frac{1}{Sampling \space rate}$ 

# Acquisition Rate

Acquisition Rate = $\frac{Memory}{Sampling \space Rate}$

# Shannon-Nyquist Theorem
If the signal is bandpass, then 

$f_{s} \geq 2f_{max}$

## Reconstruction

To reconstruct a signal from the sample, it must satisfy the following condition

$f_{s} \geq 2B$

