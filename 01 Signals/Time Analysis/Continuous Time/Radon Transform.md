This is very helpful for [[Image Processing]]

We are modelling the beam as a [[Dirac Delta Function]]

Take $g(\rho, \theta) = \int_{-\infty}^{\infty}\int_{-\infty}^{\infty} f(x,y) \delta(x\cos \theta + y\sin \theta- \rho)dx\space dy$

Basically, we are taking the [[Vector Integral#Line Integral|Line Integral]]

$$G(\omega,\theta) = \int_{-\infty}^{\infty}g(\rho,\theta)e^{-j{2}\pi \omega \rho}d\rho$$

Basically, we are looking at the intensity at a particular point and then taking the [[Fourier Transform]] 

We saw how the one dimensional expression became 2 dimensional.

Now, keep in mind that the second expression isn't the Fourier of the object, it is just the expression for the Fourier transform of the projection

By taking a series of projections, we can find out the 2D image

