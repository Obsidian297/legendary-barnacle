The constant of proportionality between charge on [[Conductor]] and the [[Electric Potential]] difference between them is called **capacitance**

$C = \frac{Q}{V}$

#caveat 
Capacitance is taken between 2 conductors. However, if we look at just 1 conductor, we assume there is an imaginary spherical conductor of infinite radius.

# Energy of Capacitor

$W = \frac{1}{2} CV^2$

# Coupling Capacitor

![[Pasted image 20250828151633.png]]

In the above circuit, we see the presence of capacitors near the input, these serve a very important function, they allow us to couple the small signal with the input DC bias.

For DC circuits, the capacitor will be acting as an open circuit - we can understand this by looking at its impedance $X_{c}= \frac{1}{j\omega C}$, DC has $\omega = 0$, which means that from the point of view of a DC signal, the capacitor has infinite impedance.

Now, from point of view of the small signal, which is an AC signal with 1kHz frequency and 20mVrms, the capacitor just acts as a resistor, allowing the small signal to pass.

The same logic applies for the capacitor attached to the drain, it only allows the AC signal to pass, which means that when we measure the output voltage, we only see the AC signal

Now, we have used electrolytic capacitors since they provide more capacitance. However, we need to be careful regarding their polarity, else they will blow. AC's reverse voltage is not nearly enough to blow up the capacitor, as the AC is being used for the small signal analysis.

# Why is Cgs different from Csg?

$$C_{12} = \frac{\Delta Q_{2}}{\Delta V_{1}}$$

This difference comes due to how capacitance is defined.

When I say $Csg$, I am measuring the charge infusion (typically the integral of current at the gate) divided by the change in voltage of the source.

Du to the non-homogenous nature of the [[MOSFET]], the change in voltage in one terminal doesn't lead to the same behaviour as the change in voltage in the other terminal

# Decoupling Capacitance

The main function of these capacitors are to smooth out the voltage provided to a component. 

Say a component is operating across VDD and GND. VDD gets a variation of +5%, the capacitor can act as a reservoir and charge until the voltage across it is equal to the appropriate voltage.

Similar function is seen if VDD decreases.

These are often needed when we use an [[Embedded System]], where fast changes are seen. [[Power]] supplies are slow to change, so adding a capacitor allows greater ability to handle the delays.

Smaller capacitors are preferred since they are faster, but they can't take as much charge. [[Open Circuits|Ceramic Caps]] are preferred since tantalum caps have higher ESR, which act as an additional [[RC Circuit]]

Also, these decoupling caps need to be [[Layout|physically close]] to the pin  

As seen in [[Parasitics]] and [[Interconnect]], we see that really high frequencies can get impeded by the circuit path. These high frequencies can cause local voltage shifts. Hence, having a cap can act as a shunt for the higher frequencies
