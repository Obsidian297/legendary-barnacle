This is the discrete version of [[Fourier Transform]]

If $r=1$ in [[Z Transform]], then we get DTFT from Z Transform

Similar to [[Laplace Transform#Conversion between Fourier Transform and Laplace|how Laplace is related to the Fourier Transform]], if the unit circle is included in the region of [[Convergence]], then Z-Transform becomes DTFT

Here, the entire spectrum ends up being periodic (period = $2\pi$)

DTFT is calculated by $$X(\Omega) = \Sigma_{-\infty}^{\infty} x[n]e^{-j\Omega n}$$

Applying [[Parseval's Theorem]] here, we get

$$\Sigma_{-\infty}^{\infty} (x[n])^{2}=\frac{1}{2\pi}\int_{2\pi}|x(\Omega)|^{2}d\Omega$$
![[Pasted image 20241118140912.png]]
![[Pasted image 20241118140831.png]]

# Further Insight

We are multiplying the signal by $e^{jn\omega}$, ie, making it in a circle

From this, we get 2 important insights
- DTFT's output is periodic
- DTFT's output is continuous 

The output being continuous raises some interesting concerns; as the reason we did the transform was to analyse the [[Nyquist Theorem|sampled signal]] cos discrete signals save memory

# [[Frequency Response]]

Here, we will take the difference equation that describes the system and use DTFT's properties to change the equation.

The delay gets converted into a phase difference.