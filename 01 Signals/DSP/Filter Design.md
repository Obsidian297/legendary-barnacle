This page deals with how to design a [[Digital Signal Processing]] circuit

Suppose I want to make a high pass [[Filter]]

I can either
- Use a high pass filter
- Subtract the output of a low pass filter

Once the filter type is chosen, depending on my [[Stability]] requirements, I can now proceed to choose if I want 

- FIR
	- Stable
	- More complex
- IIR

Now, once I have the required filter, I can now show its [[Frequency Response]]

Now, I can take the inverse [[DTFT]]

(Remember that the IDTFT takes a continuous input and gives a discrete output)
- For FIR
	- Now, we will take an appropriate window in the discrete time domain, which should have the SAME SAMPLING FREQUENCY and perform [[Convolution]] in the frequency domain
- For IIR
	- First, we make an [[Analog Filter]], which is then converted to a digital filter using the [[Bilinear Transformation]]

We need the following information:
- passband frequency
- stopband frequency
- maximum attenuation for passband
- minimum attenuation for stopband

Our path should be
1. Digital filter specifications
2. Pre-warping to get the analog filter specifications
3. Designing the analog filter
4. Warping using the bilinear transformation

# Example: Butterworth Filter

Here is our [[Fourier Transform]] representation: $$|H(j\omega)|^{2}= \frac{1}{1+\left( \frac{\Omega}{\Omega_{C}} \right)^{2N}}$$

The Butterworth filter needs to pass through the following points regardless of the [[Differential Equations#Order|Order]]

- (0,1)
- ($\Omega_{C}$, $1/\sqrt{2}$)
- $\infty , 0$

![[Pasted image 20250916104034.png]]
Here is a graphical representation for N=1

As we increase the order, we see the graph become

![[Pasted image 20250916104452.png]]

Now, the question gives us the following specifications:
- $\omega_{p} = 0.2613 \pi$
- $\omega_{s} =  0.4018\pi$
- $\delta_{p} = -0.75dB$
- $\delta_{s} = -20dB$

Now, here is our observation: the cutoff will lie between the pass and stopband

Now, we will use pre-warping, we get the following
- $\Omega_{p} = 0.8703$
- $\Omega_{s} = 1.4617$

The Y axis scale remains the same, but the label changes to $|H(j\omega)|$

Remember that our Butterworth specifications are for $|H(j\omega)|^2$ 

Hence, we will convert the attenuation in dB to magnitude

This allows us to find both the cutoff frequency and the order

Now, the order comes out to be 6.04. This means that there should be 6.04 multipliers. Hence, we need to have 7 multipliers.

We will take the number of multipliers to be our order and use that to calculate the cutoff frequency

Now, we will put this into s-plane using $j\omega\rightarrow s$

We get the following equation $|H(j\omega)|^{2}= \frac{1}{1+\left( \frac{s}{j{0}.9805} \right)^2}$

This tells us that there are 14 poles distributed on the s-plane on a circle, spaced $\frac{2\pi}{14}$ apart

But these are poles of the mod squared

We need 7 poles for $H(s)$, which means we will take the 7 poles on the left side of the $j\omega$ axis du to [[Stability]] purposes

Now, we have $$H(s) = \frac{A}{\Pi(s-p_{i})}$$

Where $A$ is the necessary gain so that the we have the necessary gain for $\Omega=0$

Now, we will use the Bilinear Transformation

# Midsem discussion

1. The very first task is sampling, ie, multiplying using an [[Dirac Delta Function#Impulse Train|Impulse Train]]
	1. Be very careful about the output at the frequency side, like if you are multiplying in time domain, [[Convolution]] happens in frequency domain
	2. Now, sample the frequency spectrum (the [[DTFT]] output)
		1. The time domain signal gets repeated
		2. The frequency domain gets converted to [[FFT]]
			1. If I have a N point sequence, I should have at least an N point DFT
		3. Before sampling, apply an Anti-Aliasing Filter, which will remove all components above half the sampling frequency
		4. Make sure the filter is stable
			1. [[Stability]] is checked by the impulse response, the sum of the mod should be less than infinity
2. Now, we have the filter equation
	1. Find the difference equation 
	2. Take the [[Z Transform]]
3. Now, using the requirements, design the filter
	1. You'll be given the analog filter requirements
		1. Do prewarping beforehand
	2. Now, using the Butterworth Equation, find the order and pole
