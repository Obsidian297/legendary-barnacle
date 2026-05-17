This deals with [[Electric Potential|energy in electric]] and [[Induction#Energy in Magnetic Field|magnetic fields]]

The energy in an electromagnetic field per unit volume can be given by

$u = \frac{1}{2}(\epsilon_{o}E + \frac{1}{\mu_{o}}B)$

Now, let's find the work done by electromagnetic forces, ie, [[Magnetostatics#Lorentz Force|Lorentz Force]], in changing the field.

${dW} = \int_{\mathcal{V}} (qE \cdot v dt)$

Using following conversions, $q \rightarrow \rho d\tau$ and $\rho V \rightarrow J$

$\frac{dW}{dt} = \int_{\mathcal{V}} (E \cdot J ) d\tau$

Using [[Ampere's Law]] with [[Maxwell's Correction]] to eliminate $J$

$E \cdot (\frac{1}{\mu_{o}}(\nabla \times B) - \epsilon_{o}\frac{\partial E}{\partial t})$

Now using one of the [[Del Operator#Product Rules|product rules]]

$\nabla \cdot (E \times B) = B \cdot (\nabla \times E) - E \cdot (\nabla \times B)$

Now using [[Motional EMF#Faraday's Law|Faraday's Law]]

$\nabla \times E = -\frac{\partial B}{\partial t}$

Finally, 

$E \cdot J = -\frac{1}{2} \frac{\partial}{\partial t}\left(\epsilon_{o}E^{2}+\frac{1}{\mu_{o}}B^{2}\right)- \frac{1}{\mu_{o}} \nabla \cdot (E \times B)$

Putin' this in the initial integral

$\frac{dW}{dt} = \int_{\mathcal{V}} -\frac{1}{2} \frac{\partial}{\partial t}\left(\epsilon_{o}E^{2} + \frac{1}{\mu_{o}}B^{2}\right)d\tau- \int_{\mathcal{V}}(\frac{1}{\mu_{o}} \nabla \cdot (E \times B) ) d\tau$

Invoking [[Divergence#Divergence Theorem|Divergence Theorem]]

$\frac{dW}{dt} = \int_{\mathcal{V}} -\frac{1}{2} \frac{\partial}{\partial t}\left(\epsilon_{o}E^{2} + \frac{1}{\mu_{o}}B^{2}\right)d\tau- \oint_{\mathcal{S}}\frac{1}{\mu_{o}}(E \times B) d\tau$

As over all of volume, the energy will be the same, the first term goes to 0 

The energy per unit time per unit area is given by

$$S = \frac{1}{\mu_{o}}(E\times B)$$

This is the Poynting Vector

# Continuity of Energy


![[Pasted image 20240617000523.png]]
The Poynting Vector will travel along the direction of propagation

# [[Power]] delivered

The power is $$P_{{avg}} = \frac{1}{2} |E_{o}|^{2}\mathrm{Re}\left( \frac{1}{\eta^*} \right)$$

$\eta$ can have imaginary components if the medium isn't lossless.

Loss occurs due to the presence of [[Charge Carriers]]

$$\epsilon^{eff}_{r} =\epsilon_{r} +\frac{\sigma}{j\omega\epsilon_{o}}$$

$$|k| = nk_{o}$$

$$n=\sqrt{ \epsilon_{r}}$$

If $\frac{\sigma}{\omega e}\gg{1}$, it is a good conductor

