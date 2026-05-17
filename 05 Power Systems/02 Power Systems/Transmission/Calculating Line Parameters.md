For  [[Power Lines]], we need to be able to calculate the parameters
# Resistance

At 60Hz, $R_{ac} = 1.02 R_{dc}$

# [[Induction]]

$$L = \frac{\lambda}{I} = \frac{\Sigma_{i=1}^{N}\phi_{i}}{I} = \frac{\Sigma_{i=1}^{N}\int \mu H \cdot da}{I}$$

This follows [[Ampere's Law]]

While performing this calculation, we make the following assumptions

1) Long isolated current-carrying cylindrical conductor with return path lying at infinity
2) The system forms a single-turn circuit, flux linking is in the form of circular lines concentric to the conductor
3) Neglecting [[Power Transmission#Skin Effect|Skin Effect]], ie, assuming uniform current density

Here, $\lambda = \frac{\mu I}{8\pi}$

This tells us that the internal inductance due to internal flux linkage is $\frac{1}{2} 10^{-7}\frac{H}{{m}} = 0.05\space mH/km$


Now for external inductance, use [[Ampere's Law]]

$$L_{12} = 2 \times 10^{-7}ln(\frac{D_{2}}{D_{1}})$$

Where $D_{1}, D_{2}$ are are distances from the centre

As the total inductance is the sum of inductances, the inductance comes out be 

$$L  = 2 \times 10^{-7} \space ln(\frac{D}{re^{-\frac{1}{4}}})$$

#elab 

The factor of $e^{-\frac{1}{4}} (= 0.7788)$ comes up as it tells us the correcting factor, ie, the fictitious conductor with no internal inductance but the same that inductance as the actual conductor 

For the return path, use the same formula and add up the inductances

## Accounting for Stranding

For a wire with $n$ strands, each strand will carry $\frac{I}{n}$ current

To calculate the inductance, where there are wires, one has $n$ strands, and the other has $m$ strands

$$L_{x}= 2 \times 10^{-7} \space ln (\frac{GMD}{GMR})$$

Where
- GMD is the geometric mean distance (distance where there is effective mutual flux) $$GMD = \sqrt[mn]{\underbrace{\Pi_{i = 1}^{n}}_{\text{for the conductor whose inductance we are measuring}} \space (\underbrace{\Pi_{j=1}^{m}}_{\text{for the other conductor}} \space D_{ij})}$$
- GMR is the geometric mean radius (distance where there is effective self flux) $$GMR = \sqrt[n^{2}]{\Pi_{i=1}^{n}\space (\Pi_{j = 1}^{n} \space D_{ij})}$$
	- Regarding $D_{ii}$, we will consider $\textbf{r'}$ 
	- Regarding $D_{ij}$, we will consider $\textbf{the physical distance}$ between them, since if we consider $r'$ for both, we're not accounting for all the flux. Hence, we go for physical distance 

#caveat 
We are neglecting skin effect in stranded conductor as we assume the current is uniformly distributed

## 3-$\phi$ Inductance

Assuming balanced conditions, ie, $I_{a} + I_{b}+I_{c}=0$ and equilateral spacing

$\lambda_{a}=2\times 10^{-7} \left(I_{a} ln\left(\frac{1}{r'}\right) + \left(I_{b} + I_{c}\right)ln(\frac{1}{D})\right)= 2\times 10^{-7}ln(\frac{D}{r'})$
 
Inductance per phase for a $3-\phi$ conductor with equilateral spacing is same as $1-\phi$ conductor

However, due to insulation related reasons, the distance is not symmetric

$$\begin{pmatrix} \lambda_{a}\\\lambda_{b}\\\lambda_{c}\end{pmatrix}=  \begin{pmatrix}ln(1/r') & a^{2}ln(\frac{1}{D_{12}}) & a ln(\frac{1}{D_{13}}) \\ aln(\frac{1}{D_{12}})&ln(1/r')&a^{2}ln(\frac{1}{D_{23}})\\a^{2}ln(\frac{1}{D_{13}})&aln(\frac{1}{D_{23}})&ln(1/r')  \end{pmatrix} \begin{pmatrix} I_{a}\\I_{b}\\I_{c}\end{pmatrix}$$

Where $a = 1\angle(120\degree)$

As we can see, the inductances being unequal lead to the the transmission lines being unequal.

To avoid this, we use $\textbf{transposition}$

Basically, at periodic intervals, we switch the position of the wires, leading to each phase having the same effective inductance

![[Pasted image 20250220093828.png]]

# Bundling

By bundling, the GMR is increased, and hence inductance per phase is reduced. As a result, reactance/phase is reduced

Surge impedance also decreases, allowing increased power transfer capacity

This also educed the [[Electrostatics#Electric Field|Electric Field]] strength at the conductor surface, reducing corona loss and radio interference.

For bundled conductor, $$GMR = \sqrt{r'd}$$ $$GMD = \sqrt[3]{D_{RY}D_{YB}D_{BR}}$$
For a transposed line, the $GMD$ becomes equal since the

$$\textbf{If not mentioned, write "assuming that the line is transposed"}$$

# [[Capacitance]]

In capacitance, we are concerned with the real radius of the line, not the fictitious value.

If we increase the distance between the two lines, the capacitance decreases, increasing the capacitive [[AC#Reactance|reactance]], decreasing the leakage current.

Using [[Electric Displacement]], we can find out the capacitance of a line.

$$D = \frac{q}{A}=\frac{q}{2\pi x}$$

$$D = \epsilon E \rightarrow E =  \frac{q}{2 \pi \epsilon x}$$


Now integrating to find the [[Electric Potential]], we can use the relation $Q = CV$ to find out the capacitance between two lines.

$$V = \frac{q}{2\pi\epsilon}ln(\frac{D_{1}}{D_{2}})$$

## Capacitance of $1-\phi$ line

$$C_{\text{line-line}} = \frac{\pi\epsilon}{ln(\frac{D}{r})}$$
$$C_{\text{line-neutral}} = 2C_{\text{line-line}} = \frac{2\pi\epsilon}{ln\frac{D}{r}}$$

$C_{\text{line-neutral}}$ helps us calculate the capacitance between a phase and the ground.

## Capacitance of $3-\phi$ Line

$$C_{\text{line-neutral}} = \frac{2\pi\epsilon}{ln(\frac{h}{r})}$$

- Find the voltage between 2 lines at every third of a transposition cycle
- Use the relation $q_{a}+q_{b}+q_{c} =0$

$$V_{ab} = \frac{1}{2\pi\epsilon_{o}}(q_{a}ln{\frac{GMD}{r}} + q_{b}ln\frac{r}{GMD})$$

$$C_{\text{phase-neutral}} = \frac{\pi\epsilon_{o}}{ln\frac{GMD}{GMR}}$$
#caveat 
Note that we will not be considering $r'$ for capacitance as internal flux is only relevant for inductance.

$$\textbf{Take r for capacitance}$$
## Effect of [[Ground]] on Capacitance

Using [[Conductor#Imaging|Imaging]], we can equivalently replace the presence of the ground by a fictitious conductor having equal and opposite charge and located as far below the surface of the round as the overhead conductor above it, such that the fictitious conductor is the mirror of the overhead conductor












