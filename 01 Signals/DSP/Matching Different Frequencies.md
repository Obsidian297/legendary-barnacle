Often times in [[Digital Signal Processing]], we need to match two systems with two different frequencies.

For this, we have the following blocks that interact with the [[Nyquist Theorem|Sampling Theorem]]

- Up-sampling/Interpolator
	- Inserting extra samples
	- I-1 samples are inserted
	- Compresses the frequency domain characteristics
		- $w_{y} = \frac{w_{x}}{I}$
	- Images of the spectrum
		- To handle the images, we will insert an LPF of $\frac{\pi}{I}$
		- The filter will be operating at the new frequency
- Down-sampling/Decimator
	- Dropping samples
	- D-1 samples are dropped
	- Expands the frequency domain
		- $w_{y} = Dw_{x}$
	- Causes [[Aliasing]]

1. Find the origin: the start of the sequence
2. Now, depending on the process, add 0s or drop samples
3. Now, add the appropriate [[Filter]]

- {1, 9, 8, 7, 14, 3, 4}
- I by 2, D by 3
	- {1, 0, 9, 0, 8, 0, 7, 0, 14, 0, 3, 0, 4}
	- {1, 0, 7, 0, 4}
- D by 3, I by 2
	- {1, 7, 4}
	- {1, 0, 7, 0, 4}


Typically, the order matters. We usually do interpolation first, then decimation

1. Consider a 3 tab weiner filter, compute optimal weights if