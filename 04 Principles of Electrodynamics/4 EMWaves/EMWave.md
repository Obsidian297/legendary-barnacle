Normally, a EMWave travelling through space, it is represented by

$g(t) = A cos[\underbrace{\omega t + kx + \overbrace{\phi}^{\text{phase difference}}}_{phase}]$

$$\frac{d\phi}{dt} = \omega$$

# What is a wave?

This is a disturbance in a medium.

Waves are fixed in shape and the velocity to be constant.

This tells us that the medium is linear

Time period = $\frac{2\pi}{kv}$

$k$ is the propagation vector, it tells us how many waves there are in a metre.

We can also use [[Complex Number#Euler's Identity|Euler's Identity]]: $$\tilde{f} = fe^{j(\omega t)}$$

Using the [[Fourier Transform]], we get

$$f(z,t) = \int_{-\infty}^{\infty}dk \hat{A_{k}}e^{i(kz-\omega t)}$$

Solving the [[Maxwell's Laws]], this gets us $$\nabla^{2}E = \mu_{o}\epsilon_{o}\frac{\partial^2 E}{\partial t^{2}}$$ $$\nabla^{2}B = \mu_{o}\epsilon_{o}\frac{\partial^2 B}{\partial t^{2}}$$
Solving these, this tells us that along the direction of propagation, there is no component of either the electric or magnetic fields.

This tells us that the EMWaves are transverse waves.

Solving them a bit further, we get $$\bar{\tilde{B}} = \frac{k}{\omega}(\hat{z} \times \bar{\tilde{E}})$$

This tells us that the electric field, the magnetic field and the propagation vector are mutually perpendicular to each other

$$B_{o}=\frac{E_{o}}{c}$$
Propagation vector $$\bar{k} = |K|\hat{k}$$
Polarisation occurs during $\hat{n}$

So a generalised equation can be written as 

$$\bar{\tilde{E}} = \bar{\tilde{E_{o}}}e^{i(\bar{k}\cdot \bar{r} - \omega t)}\hat{n}$$
$$\bar{\tilde{B}} = \frac{\bar{\tilde{E_{o}}}}{c}e^{i(\bar{k}\cdot \bar{r} - \omega t)}(\hat{k}\times\hat{n})$$
