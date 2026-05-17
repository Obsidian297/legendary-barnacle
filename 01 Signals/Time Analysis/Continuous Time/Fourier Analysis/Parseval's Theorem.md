Here, we will approximate one vector into another, in a process similar to [[Dot Product#Gram Schmidt Process|Gram Schmidt Process]]

$f = cx + e$

![[Pasted image 20240628212820.png]]

$c = \frac{f \cdot x}{|x|^2}$

$f \cdot x = 0$ means the two vectors are [[Orthogonality|Orthogonal]]

# Relation with [[Signals]]

$e(t) = f(t)- cx(t)$

$E_{e} = \int_{t_{1}}^{t_{2}} e^{2}(t) dt$

$c = \frac{\int_{t_{1}}^{t_{2}}f(t)x(t)dt}{E_{x}}$

Where $E_{x} = \int_{t_{1}}^{t_{2}} x^{2}(t)dt$, ie, the [[Signals#Signal Energy|Signal Energy]]

For signals using [[Complex Number]], we take the modulus

## Sum of Energies of Orthogonal Signals

$|z|^{2} = |x|^{2} + |y|^2$

$E_{z}= E_{x } +E_y$
# Comparing Signals

Using [[Moments of 2 Var#Correlation Coefficient|Correlation Coefficient]], we can compare how similar two signals are

$c_{n} = \frac{f \cdot x}{|f||x|}$

For comparing signals, we'd need to normalize the [[Signals#Signal Energy|Signal Energy]]

$c_{n}= \frac{1}{\sqrt{E_{f}E_{x}}} \int_{-\infty}^{\infty} f(t)x(t)dt$

# [[Convolution#CrossCorrelation|CrossCorrelaion]]



$h(t) = f(t)*g(-t)$

This helps us find the similarity between two signals that have no time overlap.

# Orthogonal Signal Space


Now, if 3 orthogonal vectors, from which we will find the error, we get

$e(t) = f - (c_{1}x_{1} + c_{2}x_{2} + c_{3}x_{3})$

Increasing to $n$ dimensions

$e(t) = f(t) - \Sigma_{n=1}^{N}c_{n}x_{n}(t)$

Now, using the above relation for $c_{n}$

$E_{e} = \int_{t_{1}}^{t_{2}} f^{2}(t)dt - \Sigma_{n=1}^{N}c^{2}_{n}E_{n}$

We can see that as we include more components, the error energy will tend to 0

Once error energy is 0, we say that the set is complete.

$f(t) = \Sigma_{n=1}^{N} c_{n}x_{n}$

This set of functions, $x_{n}$, is called [[Span#Basis|Basis Functions]]

Parseval's Theorem states that the energy of a signal is the sum of orthogonal components.

$\int_{t_{1}}^{t_{2}} f^{2}(t)dt = \Sigma_{n=1}^{N}c^{2}_{n}E_{n}$

This gives rise to [[Fourier Analysis]]

$P = \Sigma_{n=-\infty}^{\infty} \space |D_{n}|^{2}$




