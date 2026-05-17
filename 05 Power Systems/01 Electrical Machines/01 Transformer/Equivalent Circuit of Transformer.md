#equivalence 
So understand characteristics of a [[Transformer]], we use the following circuit

![[Pasted image 20240906085900.png]]

Let's understand the circuit

1) $R_{1}, R_{2}$ is the resistor used to model the copper/[[Ohm's Law|ohmic]] loss in the primary and secondary windings
2) $X_{1}, X_{2}$ is the [[Induction]] used to model the leakage fluxes in the primary and secondary windings
3) $R_{c}$ is the resistor used to model the [[Motional EMF#Eddy's Current|eddy current]] losses
   
   #elab 
   $R_{c}$ isn't the resistance of the [[Core]], it's just used to model the losses
   
   #elab 
   $R_{c}$ is high because we'd like to reduce the current as if there is more current, there will be much more power loss.
4) Current through the $X_{o}$ is the current needed to represent the current needed to [[Magnetization|magnetize]] the system to establish flux
   
   #elab 
   We'd want $X_{m}$ to be **high** so that current in the shunt branch is low

#elab 
To explain why $R_{c}$ and $X_{o}$ are in parallel, let's go step by step

1) First, we supply a voltage to the primary windings. There will be a loss among that. 
2) We need to magnetize the circuit, which will simultaneously lead to Eddy Current loss. This voltage will also be used to excite the transformer. Hence, all three need to be in parallel. Hence, the same voltage is seen across the core loss, magnetizing current and the transformer



#caveat 
We shouldn't use the word loss when dealing with [[Induction]] or [[Capacitance]] since ideally they have no [[Power]] loss

# Alternate Equivalent Circuit

![[Pasted image 20240906092423.png]]

$R_{2}' = (\frac{I_{2}}{I_{1}})^{2}R_{2} = (\frac{N_{1}}{N_{2}})^{2}R_{2}$

If we want to see the power supply, we will be looking at the primary equivalent 

If we want to see the load related behaviour, we will be looking at the secondary equivalent.

**Whichever side we are shifting the resistance, we will put that side (number of turns) in that numerator.**
# Even More Alternate Circuit

![[Pasted image 20240906094309.png]]

We can do this because the current in the shunt branch is negligible

$R_{eq} = R_{1}+R_{2}$ 

$X_{eq} = X_{1}+X_{2}$ 

We can do open circuit test to figure out the core losses

We can do short circuit test to analyse the windings.

#elab 
While doing SC test, we use rated current

#elab 

Generally speaking, Open Circuit is done on the low voltage side, since the high voltage side will have a higher voltage rating, meaning that the [[Multimeter]] required to measure that needs to be of higher rating, which means that if we short the high voltage side, we don't need to bother with measuring the high voltage side.

Similar logic for the Short Circuit Test, we short the low voltage side.
# Magnetic Equivalent Circuit

Now let's look at the [[Magnetic Circuit]] 

![[WhatsApp Image 2024-09-06 at 09.49.16_d1fdce91.jpg]]

The EEC has no physical meaning wrt the actual transformer 

For example, the self inductance of the windings isn't shown at all in EEC
