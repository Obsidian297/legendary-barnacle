These convert [[AC]] without changing the frequency
# Thyristor Control

The easiest way is to use [[Thyristor]]

![[Pasted image 20251120043912.png]]
In case of [[Diode]] in the parallel path, we get:

$$V_{o,rms} = V_{rms}\left( \frac{1}{\pi}\left[ 2\pi-\alpha+\frac{\sin(2\alpha)}{2\pi} \right] \right)^{1/2}$$

In case of thyristor being the bottom node, we get 


$$V_{o,rms} = V_{rms}\left( \frac{1}{\pi}\left[ \pi-\alpha+\frac{\sin(2\alpha)}{2\pi} \right] \right)^{1/2}$$
#elab (there is $\pi$ in the denominator because of the symmetric configuration in which there's a thyristor active each half cycle)
# Integral Cycle Control

Basically here, I turn on the thyristors for some time, and then I don't.

![[Pasted image 20251120044325.png]]

The [[Power#Power Factor|Power factor]] is $\sqrt{\frac{n}{n+m} }$

The only issu is that harmonics are introduced. 

#elab However, this usually doesn't matter since we use integral control for processes with large time periods, meaning the higher frequencies don't matter



# Other Topologies

![[Pasted image 20251120044456.png]]

![[Pasted image 20251120044515.png]]

