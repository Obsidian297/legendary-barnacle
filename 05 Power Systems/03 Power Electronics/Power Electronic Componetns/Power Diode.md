This is a special [[Diode]] which is made to handle immense amounts of voltage and current. 

We want to have both reverse blocking capability (which comes from the [[Junction]]) and low resistance, which is related to the doping. 

![[Pasted image 20250807091112.png]]

This dilemma is fixed using a lightly doped region called epitaxial region, which solves both issues:
#comeback 
- To withstand high reverse voltage, the diode must have a low-doped, thick layer that can spread the electric field and avoid breakdown.
- The low doping means that the resistance will be high



However, adding this lightly doped region increases the forward conducting resistance.

We can also repeatedly reverse bias the device if the the reverse bias voltage is half the breakdown voltage.

# Diode as a [[Switch]]

![[Pasted image 20250807092309.png]]

Even though the voltage across the diode will remain the same for some time when the input voltage has been turned off. This is due to the [[Charge Carriers]] in the junction flowing, which temporarily maintains the charge

When the reverse blocking is achieved, the current would have taken some time to go to $I_{off}$. This determines the switching speed

We also understand that the diode's model is violated when either
- $I_{D}<0$
- $V_{D}>0$

We can clearly observe this from the characteristics of an ideal diode
![[Pasted image 20250912211050.png]]


