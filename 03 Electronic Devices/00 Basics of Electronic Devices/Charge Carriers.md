
An empty state in the [[Energy Gap|valence band]] is called a hole. It is an absence of electron.

![[1_W7jg4GmEjGBypd9WPktasQ.gif]]

This gif explains how a hole moves though a semiconductor

The intrinsic carrier concentration is **the number of electrons in the conduction band or the number of holes in the valence band in intrinsic material**

Finding the charge carrier concentration, we need to find the density of states and the [[Probability]] of finding these states.
# Intrinsic Semiconductor

A perfect semiconductor with no  impurities or [[Solid State|Lattice defects]]. Essentially, we will be having no charge carriers at $0K$

Now, if we look at the scene at 300K, we get

![[Pasted image 20240812145944.png]]

This 300K temperature provides 25 milli $eV$ of [[Electric Potential]]

However, the band gap is of 1.1 $eV$ 




# Charge Carrier Concentration

Here, two terms come up, 
1) Density of State
2) [[Probability]] of finding charge carrier in these states

Density of States distribution function

Number of states per unit volume per unit energy:
$$
N(E) = \frac{1}{2\pi^{2}}(\frac{2m_{o}}{\hbar^{2}})^{\frac{3}{2}}\sqrt{E-E_{o}}
$$

For electron near conduction band



$$
N(E) = \frac{1}{2\pi^{2}}(\frac{2m^{*}_{e}}{\hbar^{2}})^{\frac{3}{2}}\sqrt{E-E_{c}}
$$

For hole

$$
N(E) = \frac{1}{2\pi^{2}}(\frac{2m_{o}}{\hbar^{2}})^{\frac{3}{2}}\sqrt{E_{V}-E}
$$

## Fermi-Dirac distribution function

$$
f(E) = \frac{1}{1+e^{\frac{E-E_{F}}{kT}}}
$$

Fermi Level is the energy level when the [[Probability]] of finding an charge carrier is half

When plotted vs energy, we get the following curve

![[Pasted image 20240819143536.png]]

At $T=0K$, every energy level before $E_{F}$ is filled, everything else is empty

Now, we can find out the number of carriers

$$n_{o} = \int N(E) f(E) \space dE$$

To find the number of charge carriers in conduction band

$$
n_{o} = \int_{E_{C}}^{\infty} \space N(E) f(E) dE = 2 (\frac{m_{e}^{*}kT}{2 \pi \hbar^{2}})^\frac{3}{2}e^{\frac{E_{C}-E_{F}}{kT}}
$$

To find the number of charge carriers in conduction band

$$
p_{o} = \int_{-\infty}^{E_{V}} \space N(E) f(E) dE = 2 (\frac{m_{h}^{*}kT}{2 \pi \hbar^{2}})^\frac{3}{2}e^{\frac{E_{F}-E_{V}}{kT}}
$$
The total number of charge carrier concentration is

$$
n_{o}p_{o} = N_{C}N_{V}e^{\frac{E_{G}}{kT}} = n_{i}^{2}
$$

Where $E_{G}$ is $E_{C} - E_{V}$, ie, [[Energy Gap]]

## Fishiness
#elab 

$$E_{i} = \frac{E_{C} + E_{V}}{2} + \frac{kT}{2} ln\left(\frac{N_{V}}{N_{C}}\right) = \frac{E_{C} + E_{V}}{2} + \frac{3kT}{4} ln(\frac{m_{e}^{*}}{m_{h}^{*}})$$

This is sus cos $E_{F} = E_{i}$ should be the average of the two.

However, this tells us that there should be a charge imbalance in the semiconductor, as the base level shifts up.

However, this is not the case.

While the density of states of holes decreases, the probability of finding a hole increases, and same but reverse for electrons. This way, the number of charge carriers for both species changes.

$$
E_{f}- E_{i} = KTln(\frac{n_{o}}{n_{i}})
$$
### Why do electrons have probabilistic distribution?

As electrons in [[Quantum Mechanics]] follow wave mechanics, we can't say exactly where the electron is, only have a guess where it is, ie, [[Uncertainty Principle]], hence why we have to use [[Probability]]

# Holes

An acceptor atom lacks an electron and can capture an electron from its neighbouring atom. On accepting the electron, the impurity atom becomes negatively charged, while a positive charge appears at the Si that lost an electron.

Thus, positive charge has moved from the first atom, which was earlier positively charged and now neutral, to the next atom, which was earlier neutral and is now positively charged.

