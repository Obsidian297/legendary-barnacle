This is the discrete version of [[Fourier Series]]

This is for Periodic Discrete [[Signals]]

An important thing to note is that the coefficients are periodic.


$$\Omega = \frac{2\pi}{N_{o}}$$
$$C_{k+N_{o}} = C_{k}$$
#elab 
This point has been brought up in [[Nyquist Theorem]] as well, the discrete version of sin need not be periodic. It is only periodic if $\Omega$ is an integer

$$C_{k} = \frac{1}{N_{o}}\space\Sigma_{0}^{N_{o}-1}\space x[n]e^{-jk\Omega n}$$

Where $C_k$ is 

$$x[n] = \Sigma_{k=0}^{N_{o}-1} C_{k}e^{j({kn\Omega})}$$

From [[Parseval's Theorem]], we get 

$$\frac{1}{N_{o}}\Sigma_{0}^{N_{0}-1}|x[n]|^{2}= \Sigma_{0}^{N_{o}-1}|c_{k}|^{2}$$








