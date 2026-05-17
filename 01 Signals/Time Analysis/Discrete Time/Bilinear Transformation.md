# Converting [[Laplace Transform]] to [[Z Transform]]

Whatever [[Control System#Transfer Function|Transfer Function]] I have for the analog filter, I will make the following change $s = z-1$, but there are a few issues

- The $j \omega$ axis hasn't been converted to the [[Unit Circle]]
- A stable analog filter can become an unstable filter in the digital domain

Instead, I can do the following change $$s = \frac{z-1}{z}$$
Now, the mapping makes the entire left half into a circle that lies inside the unit circle, with its diameter at the origin and (1,0)

However, this isn't an appropriate transform either, since we aren't able to get high pass filters at all

We can use a bilinear transform as follows
![[Pasted image 20250916101908.png]]

However, there is an issue, we are squeezing the infinite frequency into a finite band

The final idea is to use this conversion $$s=\frac{2}{T}\frac{z-1}{z+1}$$
We see that we can break it down into the real and imaginary components $$\sigma = \frac{2}{T}\frac{r^{2}-1}{1+r^{2}+2r\cos(\omega)}$$
$$\Omega = \frac{2}{T}\frac{2r\sin \omega}{1+r^{2}+2r\cos \omega}$$

We see that when $r=1\rightarrow \sigma=0$, which means that the j$\omega$ axis is being perfectly mapped to the [[Unit Circle]]

Now, $\Omega$ corresponds to the analog frequency, which means since we are only interested when $r=1$, $$\Omega = \frac{2}{T}\tan \frac{\omega}{2}$$
#elab T is not sampling time, it is some scaling factor. If it isn't mentioned, take $T=1$
# Pre-warping
We see that if we implement a bandpass filter in analog domain, at lower frequencies, it will be digitally mapped perfectly, but as the frequencies increase, there is a lot of distortion

$$\Omega_{p} = 2\tan \frac{\omega_{p}}{2}$$



