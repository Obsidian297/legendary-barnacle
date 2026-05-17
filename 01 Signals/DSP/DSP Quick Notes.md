# Digital Domain

Here, we are dealing with 2 types of discretisation
- Discretisation in Time
- Discretisation in Values
	- In this course, this doesn't seem to be put in place

## DTFT

[[DTFT]] takes a discrete input and gives us a periodic continuous function in the form of a circle, whose phase ranges from $-f_{s}\rightarrow f_{s}$

$$X(\Omega) = \Sigma_{-\infty}^{\infty}\space  x[n]e^{-j \omega n}$$

This is a specific version of the [[Z Transform]], where $r=1$ in $z=re^{j\Omega}$

## Impulse Response

When we take the DTFT of the impulse response $h(n)$, we get $H(e^{j\omega})$

This tells us how the system will behave, since any signal can be broken down into a series of impulses

This gives us the transfer function of the system
## Sampling

Some math insight about how sampling works
![[Pasted image 20250920232217.png]]

This explains why the spectrum repeats around multiples of sampling frequency
### Aliasing

![[Pasted image 20250920232008.png]]

Aliasing is a consequence of sampling at low frequencies, we are no longer able to distinguish between the spectrum that we want and the spectrum at a multiple of the sampling frequency

# Filter

## Poles and Zeroes

These characterise the behaviour of the transfer function.

If we go near a zero, we'll see that the magnitude drops. In fact, if we cross the zero, the magnitude drops to 0

If we go near a pole, we'll see the magnitude sharply rise. If we cross a pole, the magntiude shoots upto $\infty$

Depending on the location of the poles, we can characterise the filter

- if the poles are on the origin, it is an FIR
- If the poles are anywhere else, it is an IIR

## All Pass Filter

Here, the poles and zeroes are reciprocals of one another

# [[FFT]]

This is how we come to FFT

I will parallelly explain both the time and frequency domain behaviour


|                              | TIME                                                                                   | FREQUENCY                                                                                                                   |
| ---------------------------- | -------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------- |
| Initially                    | We have a continuous signal                                                            | Taking the [[Fourier Transform]], we have its spectrum                                                                      |
| Sampling in Time domain      | We have converted the continuous signal into a signal that is discretised in time      | The spectrum now repeats at the sampling frequency<br><br>Remember that the frequency spectrum is in continuous time domain |
| Sampling in Frequency Domain | Now, the time domain signal will be repeating<br><br>This is called decimation in time | Now we have done discretisation in time domain                                                                              |


Here, circular convolution is performed

## Properties of circular [[Convolution]]

- The lengths of the two arguments have to be the same
- circular shift is performed
- the output length is the same as the input lengths
- We can perform it using matrix multiplication

![[Pasted image 20250902104729.png]]

Where $W_{n} =e^{-\frac{j2\pi}{n}}$