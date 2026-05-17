Here, we will be Deriving [[Basics of Solving Circuits]] by applying [[Maxwell's Laws]]

This refers to KCL, KVL

We need to realise that the circuit we draw is a mental abstraction. There's a lot of physical parameters that we ignore for sake of convenience that at radio frequency, we cannot ignore.
# KCL
First, let's derive [[Magnetostatics#Continuity Equation|Continuity Equation]]

$$\nabla\times\bar{H} = \bar{J} + \frac{\partial \bar{D}}{\partial t}$$
$$\nabla\cdot\bar{D} = \rho_v$$

Now, using the fact that [[Del Operator#The Divergence of Curl is 0|the divergence of the curl is 0]], we see that we get $$\nabla\cdot\bar{J}+\frac{\partial}{\partial t}\rho_{v}=0$$

If we convert it into [[Integral Calculus]], we get$$\int\int_{S}\bar{J}\cdot ds + \int\int\int\frac{\partial}{\partial t}\rho_{v} = 0$$
$$\Sigma i = -\frac{\partial}{\partial t} Q_{enc}$$

This is a long winded way to come at KCL. However, it's only equal to KCL when the charge becomes 0, which happens when

- We are operating at DC
- The volume is tending to 0

This tells us that the algebraic (algebraic refers to adopting a sign convention) sum of currents entering the node is proportional to $2\pi f V$

Let's look at the [[Soldering]] balls that get formed. At sufficiently high frequencies, the solder balls acts like a [[Capacitance]]

Let's take a simple example, a capacitor from [[Open Circuits]]. This won't really function at high frequencies because the [[Induction]] of the wires starts becoming very significant, making it form like a tanked [[RLC Circuit]]

In RF design, we see that we cannot design using discrete components, all components are made on the [[PCB Design]] directly

# KVL

Now looking at a loop.$$\Sigma E = -j\omega\int\int B\cdot ds$$

We can say that the RHS is approximately $-j\frac{2\pi c}{\lambda}\tilde{B_{avg}} A$
# Telegrapher's Equation

Look back at [[Modelling Circuits#Lumped Circuit Model|lumped circuit model]], it's not always valid.

Let's see how to make it into the distributed version

![[Pasted image 20250829123329.png]]

However, generally, we prefer solving the Maxwell's equations

We have added a [[Conductor]] in parallel, which helps in two ways

- It allows us to model current which is in [[phase]] with the applied voltage
- It helps us model a leaky capacitor (an [[RC Circuit]])

We will use [[Basics of Solving Circuits#Thevinin's Theorem|Thevinin's Theorem]] to simplify the circuit

![[Pasted image 20250902113852.png]]

Using similar [[Power Lines#Two Port Network|analysis as seen here]], we will proceed.

$$\frac{d\tilde{V}}{dz} = -(R+j\omega L)\tilde{I}(z)$$
$$\frac{d\tilde{I}}{dz} = -(G+j\omega C)\tilde{V}(z)$$

These get reduced to 
![[Pasted image 20250902115506.png]]
![[Pasted image 20250902115442.png]]

$$\gamma = \pm j \omega\sqrt{LC}$$
$$\beta = \omega\sqrt{LC}$$
We will define a familiar term, the characteristic impedance $$Z_{C}=\sqrt{\frac{R+j\omega L}{G+j\omega C}}\approx\underbrace{\sqrt{\frac{L}{C}}}_{\text{Assuming low losses}}$$

Remember that the $L,C$ are defined per metre, meaning that the $Z_{C}$ is constant for any length


Now, let's compare this to [[EMWave]], where we see many similarities between the wave equation and the telegrapher's equation

Hence, we get the following equations

# Looking at the fields

- $D(z=a) = D(z=b)$
- [[Electrostatics#Electric Field|Electric Field]] is constant along the conductor
- For [[Capacitance]] per unit area, we use $\int\int\bar{D}\cdot\bar{ds} = Q_{enc}$ and then use $C = Q/V$

# Shifting Origin

We will keep the direction of the axis the same, but shift our origin to the load, causing our equations to change to 

$$\tilde{V}(l) = V^{+}e^{+j\beta l} + V^{-}e^{-j\beta l}$$
$$\tilde{I}(l) = \frac{1}{Z_{c}} (V^{+}e^{+j\beta l} -V^{-}e^{-j\beta l})$$

We will define a new coefficient called the reflection coefficient:
$$\Gamma(l) =\frac{V^{-}e^{-j\beta l}}{V^{+}e^{+j\beta l}} = \Gamma_{Load}e^{-j2\beta l}$$

There is another way to find $\Gamma_{Load}$ $$\Gamma_{L}=\frac{Z_{L}-Z_{C}}{Z_{L}+Z_{C}}$$

Now, let's check for various loading conditions

- Short Circuit: $\Gamma_{L}= -1$
- Open Circuit:
	- This is more complex to handle as there are a lot of possibilities: infinite resistance, but finite impedance, etc
	- This reduces to $\Gamma_{L}=1$
- $Z_{C}= Z_{L}$: $\Gamma_{L}=0$
	- This is called a matched load
- If the load is purely imaginary, $\Gamma_{L}=1\angle\theta$

At any given point, the voltage would be $$\tilde{V}(l) = V^{+}e^{+j\beta l}(1+\Gamma (L))$$
the voltage at any given point and see that the magnitude of the voltage at any length is given by $$|\tilde{V}(l) | = |V^{+}||1+\Gamma(l)|$$We define a ratio called the Standing Wave Ratio, which is the ratio of the maximum amplitude divided by the minimum amplitude.

If the both the forward and backward wave have the same amplitude, then the SWR is infinite.

A partial standing wave means that the forward and backward amplitudes aren't equal, and [[Power]] moves in the direction of the larger wave

For a voltage standing wave, we get $$VSWR = \frac{1+|\Gamma(l)|}{1-|\Gamma(l)|}$$

For a purely reactive load, we get that there is no power transfer. This is because resistive loads are needed for [[Power Transmission]]

The voltage is maximum when $l = \frac{\phi_{\Gamma}-2n\pi}{2\beta}$

## Impedance Transformation

The impedance changes depending on where we measure it. $$Z(l) = Z_{C}(\frac{Z_{L}+jZ_{C}\tan(\beta l)}{Z_{C}+j Z_{L}\tan(\beta l)})$$
![[Pasted image 20250924185133.png]]
Impedance is the periodic function of period $\lambda/2$

# Stub Matching

To get a higher VSWR, we need to match the impedances

We'll add a stub in parallel to the load.

Once properly matched, there will be less standing wave before the stub was attached

Generally, the stub is either open or short circuit. We choose this because we don't want the stub to draw power

There are three variables:
- Where the stub is attached
- How long the stub is
- Is it short circuited or open circuited

Now, we define the following terms:
- z(AB) = $\frac{Z_{l}}{Z_{c}}$
- Y(AB) = 1/Z(AB)
- Z(CD) = 1+j0
- Y(CD) = 1+j0
- Y(IJ) = 0 for open circuit, infinite for short

It lies on the unit circle, ie, it has purely imaginary component

The impedance at EF can be given as jX(stub). This means that the admittance is jB(stub)

y(GH) = 1-jB(stub)

We will be finding two values for the stub, which will be mirror images along the X axis

Now, we will find the intersection of that admittance value with the unit circle.

We will see that the for GH1, the EF1 will lie on the opposite side

(AB-GH) tells us the attachment length, (EF) tells us the stub length