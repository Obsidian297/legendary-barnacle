![[Pasted image 20241115112531.png]]

Here, the principle of [[Induction]] is used. Electricity is induced by [[EMI]] rather than direct connection.

It differs from [[DC Motor]] as the field supply is [[AC]]
# Travelling Magnetic Field

This is a [[Magnetostatics#Magnetic Field|Magnetic Field]] that is 

- $120 \degree$ time delayed
- $120$ [[Basics of Machines#Electrical Angle|electrical angle]] space delay of the magnetic axes.


![[Pasted image 20241115112228.png]]

# Working of Induction Motor

- Once field is established and is travelling, EMF is induced in the [[Conductor]], causing it to move
- If the synchronous speed (speed of field) = speed of rotor, no EMF is generated, and then the rotor slows down
- It's the relative motion that causes current
- The travelling magnetic field and the rotor move in the same direction

$$N_{S}=\frac{120f}{p}$$
This is the speed of the travelling magnetic field with respect to the windings 

Way to represent the speed of the rotor speed is with slip

$$\%slip = \frac{N_{s}-N_{rotor}}{N_{s}}\times100 $$
If slip is negative, then the induction machine is acting as a generator


Rotor Frequency = $sf_{s}$

$$P_{airgap} = \frac{I_{2}^{2}R_{2}}{s}$$
$$\tau_{induction} = \frac{60P_{airgap}}{2\pi N_{s}}$$
# Motor Characteristics

![[Pasted image 20241115142855.png]]

Using a variable frequency drive, we can shift the characteristics of the motor

# #equivalence circuit of Induction Motor

![[Pasted image 20241116083802.png]]

This is basically [[Transformer]] but short circuited


## Fan: [[Modelling Circuits]] 

#application 
![[WhatsApp Image 2024-11-19 at 09.17.45_3314210f.jpg]]
Here, we are modelling the [[Power Transmission#3 Phase Phase Phase AC|2 Phase Supply]] using just 1 supply. Hence, we'll insert a [[Capacitance]] to model the $90\degree$ phase difference

We'll add the capacitance to the winding which is lagging less