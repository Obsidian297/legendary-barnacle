Now, we will be applying an external voltage and observe the changes made to the [[Junction]] and [[Energy Gap]]

# PN Junction

$W = \sqrt{\frac{2 \epsilon \Delta V_{C}}{q} (\frac{1}{N_{A}}+\frac{1}{N_D})}$

![[Pasted image 20240925001243.png]]

With this, we make the following analysis

- The direction of the internal electric field and the external electric field affect the net electric field.
- With forward bias, the voltages cancel out

## [[Currents in Semiconductor]]

When there's no external voltage, the drift and diffusion currents have the same valu.

To find the relation between the minority electron carriers in the p-region of the depletion edge and the electron carriers in the n-region

$$
n_{p_{o}} = n_{n_{o}}\exp(\frac{-V_{bi}}{V_{T}})
$$


If $V_{a}>0: E\downarrow$
$\Delta n, \Delta p \uparrow$ 

As the electric field decreases, the drift current tends to 0.

However, since the concentration increases, the diffusion current increases.

$$J_{o} = \frac{qD_{n}}{L_{n}}n_{p_{o}}+ \frac{qD_{p}}{L_{p}}p_{n_o}$$

## For $V>0$

$$J = J_{o}(\exp(\frac{V_{A}}{V_{T}})-1)$$

## For $V < 0$

$$J = -J_{o}$$

# Varacter Diode

This is voltage dependent [[Capacitance]] [[Diode]]

$C = \frac{\epsilon A}{W} = \sqrt{\frac{K}{V_{bi} + V_{a}}}$

[[Junction Capacitance]]

# Quasi Fermi Level

Majority [[Charge Carriers]]' quasi Fermi Level will stay around the Fermi Level, however, the minority charge carriers' fermi level changes a lot