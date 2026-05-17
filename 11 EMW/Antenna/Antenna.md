To make the [[EMWave]] go a certain direction, we use an antenna, which acts as a waveguide

Assuming the wave's boundary is a perfect electrical [[Conductor]], ie, there is only normal [[Electrostatics#Electric Field|Electric Field]]

To define the wave, we need to define two number, $\theta,\phi$ as seen from [[Spherical Coordinates]]

The wave needs to pass along the z-axis

Since there is no [[Power]] dissipation along the x or y direction, it is a standing wave in the x and y axes

The x-size is $a$, while the y-size is $b$

$$a = m \frac{\lambda_{x}}{2}\rightarrow k_{x} = \frac{m\pi}{a}$$
$$b = m \frac{\lambda_{y}}{2}\rightarrow k_{y} = \frac{n\pi}{b}$$

Where 
- $\lambda_{x}$ is the distance between successive waves when they cross the x axis
- $m,n$ take discrete integer values

Using the above equations and $k_{z} = \beta$

$$k_{x}^2+k_{y}^{2}+\beta^{2}=\frac{\omega^{2}n^2}{c^2}$$

This means $$\beta = \sqrt{\omega^{2 \mu \epsilon}- \left( \frac{m\pi}{a} \right)^2-\left( \frac{n\pi}{b} \right)^2 }$$

If $\beta$ turns out to be imaginary, this means that our wave's power dissipates as it goes along the waveguide.

At one specific value of $(m,n)$, $\beta$ will be 0. This is called the cutoff frequency

$$\omega_{m,n}^{co} = \frac{1}{\mu \epsilon} \sqrt{  \left( \frac{m\pi}{a} \right)^2+\left( \frac{n\pi}{b} \right)^2}$$

This reduces to$$f_{m,n}^{co} = \frac{c}{2n_{{die}}}\sqrt{ \left( \frac{m}{a} \right)^2+\left( \frac{n}{b} \right)^2 }$$


Higher the mode, higher the cutoff index

We divide the frequencies into the following regions:
- From 0Hz to the first cutoff frequency (usually (m,n) = (0,1) or (1,0)), this is the fully cutoff frequencies
	- This is useful as these frequencies get fully attenuated by the waveguide, which can be used in [[Instrumentation]]

# Infinitesimally [[Dipole]] Antenna 


