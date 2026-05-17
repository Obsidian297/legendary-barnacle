Here, we will be looking at the [[Power Transmission]] 

Load flow is the $\textbf{steady state analysis}$ of an interconnected [[power]] system during normal operation.

We assume that the power system operates under balanced condition, in [[Per Unit Representation#One Line Diagram|one line diagram]]


#elab 
We will be using [[Basics of Solving Circuits#Nodal Analysis|nodal-voltage method]] to analyse the system, using $VY = I$, since we are interested in the current and in a [[Power System]], all appliances are connected in parallel. Hence, we won't be using [[Ohm's Law]], since In a power system, we know the powers rather than currents.

Nodal admittance forms a set of linear equations using [[Complex Number]]

$_{G}$ stands for Generate
$_D$ stands for Demand

It is important to have a separate method from that seen in [[Power Lines]] as there is variable demand and variable [[Generation]] due to presence of renewables, as well as being able to handle multiple sources of power, which simulates a real life grid

We will be making heavy use of [[Root Finding]]

We are interested in the net injection of power from each side.

$$S_{net}= S_{G}-S_{D}$$

We are interested in the net injection in the bus

Assuming $\Pi$ model, we get the following admittance [[Matrix]]

$$\begin{vmatrix}I_{1} \\ I_{2} \end{vmatrix} = \begin{vmatrix}Y_{11} & Y_{12}  \\ Y_{21}&Y_{22}  \end{vmatrix}\begin{vmatrix}V_{1} \\ V_{2} \end{vmatrix}$$

In general

$$I_{i} = \Sigma_{k = 1}^{n} \space Y_{ik}V_{k}$$

Where $i = 1, 2 ... n$,
where $n$ is the number of buses

$$Y_{ii} = \frac{I_{i}}{V_{i}}|_{\text{all } V = 0 \text{ except } V_{i}}$$

This gives us the short circuit driving point admittance or the self admittance at the $i^{th}$ bus

$$Y_{ik} = \frac{I_{i}}{V_{k}}|_{\text{all } V = 0 \text{ except } V_{k}}$$

This gives us the short circuit transfer admittance between $i^{th}, k^{th}$ bus

Actually, 

$$Y_{ii} = \Sigma\text{Admittances coming out of Bus } i$$
$$Y_{ij} = -\Sigma\text{Admittances between }i,j$$


Now using the [[Power]] equation

$$S_{i}^{*} = V_{i}^{*}I_{i}$$
$$S_{i}^{*} = V_{i}^{*}\Sigma_{k=1}^{n}\space Y_{ik}V_{k}$$
Using [[Phase#Phasor|Phasor]]

$$S_{i}^{*} = |V_{i} |\Sigma_{k=1}^{n}\space |Y_{ik} ||V_{k}|\angle({\theta_{ik} + \delta_{k} - \delta{i}})$$
Breaking down into real and imaginary components

$$P_{i}=|V_{i} |\Sigma_{k=1}^{n}\space |Y_{ik} ||V_{k}|cos({\theta_{ik} + \delta_{k} - \delta{i}})$$
$$Q_{i}=-|V_{i} |\Sigma_{k=1}^{n}\space |Y_{ik} ||V_{k}|sin({\theta_{ik} + \delta_{k} - \delta{i}})$$

Given the above equations, we will know at least 2 of $P, Q, |V|, \angle{\delta}$ and will need to compute the others.
# Types of Buses in Power Systems

## Reference Bus



## Load Bus

Here, no power is being generated. Load bus comprises of 80% of the buses in a system.

## Generator Bus

This bus always has a generator connected to it

Here, we can specify $P, |V|$

Prime mover controls the active power generation, while the field excitation controls the voltage.

There should be at least one generator which acts as our phase reference.

## Voltage Controlled Bus

Here, no generator is connected to it.

$P_{i}=-{P_{D}}_{i}, Q_{i}=-{Q_{D}}_{i}$

Voltage is maintained with the help of reactive power compensator

We need to calculate $\angle{\delta}$

# Using [[Numerical Methods]]

## [[Root Finding]]

Since the values have such variance, it's not easy to guess the initial value of the iteration can be a [[Complex Number]]

1) Set $x^{(0)} =  1\angle{0}$ [[Per Unit Representation|pu]] is the flat volt
2) Use the calculated valu as the next valu

# Power Flow Diagram

1) Find $S_{G}, S_{D}$
2) The [[Power]] transmitted along the line is $S_{G}-S_{D}$
3) The power will be the [[Complex Number#Conjugate|conjugate]] of $S_{i}$
4) The directions depends on the [[Phase]], ie, it flows from higher voltage angle to lower angle 


This is derived from the [[Power Transmission]] equation in [[Power Lines]]

Assuming very close to loss less line, we see

$$P = \frac{|V_{S} ||V_{R} |}{|X|}sin(\delta_{R}- \delta_{S})$$
For power to be transferred from one end to the other, the sin term has to be positive
