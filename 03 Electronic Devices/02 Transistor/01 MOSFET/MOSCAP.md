This refers to the two terminal structure of the [[MOSFET]]. Here, we only care about the gate and body.

![[Pasted image 20250625001653.png]]

It is called MOSCAP, because the structure forms a [[Capacitance]].

# Flatband Voltage

This is the voltage needed to remove all charge when the gate and body are shorted.

In other words, it's the voltage needed to flatten the [[Energy Gap]]

The way to derive it is that

- When undergoing [[Voltage Application]], some will be across the oxide, some will be across the surface, and the rest will be the difference in work function between metal and semiconductor. In other words $$V_{GB} = \phi_{MS} + \psi_{ox}+\psi_s$$
- At flatband voltage, there will be no voltage across the semiconductor
- The voltage across the oxide can be found by using the voltage relation between capacitance and voltage. 
$$V_{FB} = \phi_{MS} -\frac{Q_{o}}{C_{ox}}$$
Here, $Q_{o}$ is the surface charge 
# Biasing

![[Pasted image 20241104143559.png]]

Now taking $V_{FB}$ as our initial bias, and assuming $p$ type semiconductor

We now see the various behaviours.

## Accumulation

Here, $V_{GB}<V_{FB}, \psi_{S} <0$

This is called accumulation mode because the majority [[Charge Carriers]] have **accumulated** at the surface

#elab 
Think of it like this, take flatband as reference. 
1. Now, I am supplying less than the reference voltage. 
2. This means that the metal surface will be negatively charged. 
3. This means that holes will be attracted, and will appear near the semiconductor surface
Hence, accumulation

## Depletion

Here, $V_{GB} > V_{FB}, \psi_{s}>0$

This is called depletion because the majority charge carriers are not seen at the surface. 

Think of it like this, take flatband as reference voltage
1. I am supplying more than the reference voltage
2. This means that at the metal surface, positive charges will be present
3. This means that in the semiconductor body, holes (since this is a $p$ type semiconductor) will be repelled, leaving negative ions at the surface

The majority carriers have been **depleted**

## Inversion

Here, $V_{GB}>>V_{FB}$

The surface potential $\psi_s$ is so large that electrons start to pop up at the surface. 
This is a p type semiconductor, yet electrons are being called. 

This change in behaviour is called **inversion**

Now in just MOSCAP structures, inversion is a slow process. These electrons are generated due to thermal agitation. Now in MOSFET, due to n channels providing electrons, inversion happens much faster

$$n_{surface} = N_{A}e^{\frac{\psi_{s}-2\phi_{F}}{\phi_{t}}}$$

![[Pasted image 20250625005554.png]]

# General Analysis
We want to analyse the situation for a general applied voltage $V_{GB}$.

Using [[Charge Carriers]] and [[Laplace's Equation]], we get the following equations. 

![[Pasted image 20250625014650.png]]

![[Pasted image 20250625014136.png]]

$$Q_{C}=-sgn(\psi_{S})\sqrt{2q\epsilon_{s}}\sqrt{\underbrace{p_{o}\psi_{t}(e^{\frac{-\psi_{s}}{\phi_{t}}}-1)}_{\text{hole conc}}+\underbrace{(N_{A}-N_{D})\psi_{s}}_{\text{dopant ion conc}}+\underbrace{n_{o}\psi_{t}(e^{\frac{-\psi_{s}}{\phi_{t}}}-1)}_{\text{elec conc}}}$$
Finally, using the really above equations (charge [[Conservation]] and [[Basics of Solving Circuits#KVL|KVL]]), we get

![[Pasted image 20250625015103.png]]

Where $\gamma$ is body effect coefficient

Now plotting, we get

![[Pasted image 20250625015328.png]]

## Deep in Depletion

Here, $\psi_s$ is larger than $\phi_t$, but less than $\phi_F$

This leads to following relation

![[Pasted image 20250625015725.png]]

![[Pasted image 20250625015809.png]]

## Inversion

Using [[Understanding Electronic Devices]], we get

![[Pasted image 20250625020258.png]]

![[Pasted image 20250625020748.png]]

This predicts the types of inversions

![[Pasted image 20250625021338.png]]

![[Pasted image 20250625021405.png]]

### Strong Inversion

It is incorrectly assumed that the strong inversion starts at $2\phi_{F}$.

It actually starts at $2\phi_{F} + \Delta \phi$ 

We have the following relation between interface charge and $V_{GB}$

$$Q_{I}=-C_{ox}(V_{GB}-V_{TO})$$

Where $V_{TO} = V_{FB} + \phi_{o}+\gamma\sqrt{\phi_{o}}$

It is important to note that $V_{TO}$ corresponds to a voltage in the medium inversion layer.

#elab 
This interface charge is due to [[Dipole]]

![[Pasted image 20250625142808.png]]

### Weak Inversion

This is the inversion that occurs between $\phi_{F}, 2\phi_{F}$ 

Here, the interface charge equation simplifies to $$Q_{I} = -\frac{\sqrt{2q\epsilon N_{A}}}{2\sqrt{2\phi_{F}}}\phi_{T}e^{\frac{V_{GB}-V_{MO}}{n_{o}\phi_{T}}}$$

![[Pasted image 20250625144327.png]]

# Capacitance Measurement

We come up with the following equivalent circuit

![[Pasted image 20250625145052.png]]

This is derived from
> [!NOTE]- Proof
> $C_{GB}=\frac{dQ_{G}}{dV_{GB}}$
> Using KVL, we get
> $\frac{1}{C_{GB}} = \frac{dV_{GB}}{dQ_{G}} = \frac{d\psi_{ox}}{dQ_{G}} + \frac{d\psi_{s}}{-dQ_{G}}$
> 
> The minus sign comes because the charge in the semiconductor is opposite that of the oxide
> 
> $\frac{1}{C_{GB}} = \frac{1}{C_{ox}}+\frac{1}{C_{c}}$
> 
> Now looking at $C_{c}$, the small signal capacitance
> 
> $C_{c}= -\frac{dQ_{c}}{d\psi_{s}}= \frac{-dQ_{B}}{d\psi_{s}}+\frac{-dQ_{B}}{d\psi_{s}} = c_{body} + c_{interface}$

We get the following plot

![[Pasted image 20250625150819.png]]

The dashed line is followed if the enough time isn't given for the charges to generate

The reason deep depletion occurs is because the
# Three Terminal Device

Here, the third terminal is the n type contact, representing either the source or the drain.

We work under the assumption that the n type region is much more heavily doped than the p type region.

We observe 4 cases

- $V_{GB}=V_{FB}$
- $V_{GB}$ is causing inversion

In above two cases, the contact is shorted to the body. However, if we short or open the connection, it doesn't make a difference here.

- Applying $V_{CB}$ means reversed bias, inversion layer decreases
- To restore the inversion layer, increase $V_{CB}$

We notice that the surface potential is competing with $V_{CB}$

![[Pasted image 20250626073346.png]]

As $V_{CB}$ is increased, $V_{GB}$ needs to increase to maintain inversion. We notice that all the quantities shift to the right.

![[Pasted image 20250626073515.png]]

# Body Effect

We see how increasing $V_{CB}$ decreases the amount of inversion. To maintain the same level of inversion, $V_{GB}$ needs to increase.

The Body Effect states that the increase in $V_{GB}$ is much more than the increase in $V_{CB}$

We can liken $V_{CB}$ to be the reverse bias voltage between CONTACT and BODY. Increasing the reverse bias widens the depletion layer.

As the depletion layer has widened, the depleted ions are further exposed.

As $V_{GC}$ has not changed, the charge on the oxide will remain the same. For the purpose of charge balance, this means that free electrons in the interface will go away, and depleted ions will take their place.

Thus, inversion has decreased

$$V_{T} = V_{FB} + \phi_{o} + \gamma\sqrt{V_{CB}+\phi_{o}} $$
$$V_{T}= V_{TO} + \gamma(\sqrt{V_{CB} + \phi_{o}} - \sqrt{\phi_{o}})$$

# Pinch-off Voltage

Using the equation $Q_{I}=-C_{ox}(V_{GB} - V_{T}(V_{CB}))$, which is valid for strong inversion, we see that when $V_{T} = V_{GB}$, the interface charge is 0.

That voltage is called the pinch-off voltage. 

It is important to note that this voltage occurs outside the region of validity of the charge equation

As $V_{DS}\uparrow,\text{actual channel length}\uparrow$ 

We see that the channel has been pinched off. The current still flows from $S\rightarrow D$, but that is due to [[Currents in Semiconductor#Drift Current|drift current]]




