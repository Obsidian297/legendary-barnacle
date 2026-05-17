These are ways to compute [[Fourier Series]] in accordance to [[Big O]]
# DFT

When we sample the frequency domain, the time domain [[Signals]] become periodic

If we multiply the sampled spectrum, circular [[Convolution]] takes place. 

However, this is useless. [[Aliasing]] occurs

We'd like to obtain behaviour of the system's [[Response]]

Hence, we can get the impulse response by doing zero padding.

The amount of zeroes we add equal to the spaces equal to the length of the linear convolution

The process of DFT is

1. Take the [[Z Transform]]
2. Sample the frequency spectrum $$X(k) = \Sigma_{n=0}^{M+N-1} x(n)e^{\frac{-j 2 \pi n k}{N}}$$
3. Add zero padding, at least make the circle $M+N-1$ length
4. Multiply the spectra
5. Take inverse DFT $$x(n) = \frac{1}{N}\Sigma_{k=0}^{M+N-1} X(k) e^{\frac{j 2\pi n k}{N}}$$

This is a large number of operations, and given the hardware limitations, it is apt to say that DFT can't be done on anything useful

In fact, each [[Complex Number]] multiplication relates to 4 real multiplications

# Twiddle Factor

We will define a new factor: $$W_{N}= e^{-\frac{j2\pi}{N}}$$

W will call this the twiddle factor

Now, we will redefine the input signal as 2 signals, the odd and even indexed sequences.

$$X(k) = \Sigma_{n=0}^{N-1}x(n)W_{N}^{nk} = \Sigma_{r=0}^{N/2-1}x(2r)W_{n}^{2rk} + \Sigma_{r=0}^{N/2-1}x(2r+1)W_{n}^{(2r+1)k}$$


Rearranging $W_{n}^{2rk}$ as $W_{n/2}^{rk}$, this allows us to split the DFT's multiplication from $N^{2}\rightarrow 2(\frac{N^{2}}{2})+N$

We can reduce this more in similar fashion to [[Sorting Algorithm#MergeSort|Merge Sort]]

Our final time complexity comes out to be $\frac{N}{2}\log_{2}N$ for a radix 2 algorithm

We see that the order of the FFT has its [[Bits]] reversed (0, 4, 2, 6, 1, 5, 3, 7)

# Butterflies

When dealing with DFT, it is convenient to split it using butterflies

![[Pasted image 20250902104729.png]]

Notice how the twiddle factor for the initial butterfly is negative of the other

# Implementing [[Filter]]

Often, it is much easier to implement the filter by performing the DFT, multiply and then take the IDFT.

Remember about the following #caveat 
1. The input comes serially, so we must convert it into parallel so that we we can take the FFT
2. We will need to convert the output from parallel to serial
3. While converting from serial to parallel (or vice versa), make sure to have a block that performs zero padding


# Decimation in Frequency




