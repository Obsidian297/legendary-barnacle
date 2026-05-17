

![[WhatsApp Image 2024-10-25 at 08.49.35_92845be7 1.jpg]]

$P_{loss} = P_{ohmic} + P_{core} + P_{friction}$

Where $P_{core}$ is the rotor losses due to magnetic flux. Stator will not experience $\frac{d\Phi}{dt}$, it need not be laminated. However, rotor needs to be laminated.


$\% n = \frac{P_{out}}{P_{out}+P_{loss}}$

$P_{out}$ is also $P_{mechanical}$

The power of the motor is the difference between the field and armature circuits is what's given out by the rotor.

Look at the [[Magnetic Circuit|magnetomotive force]] vectors. The forces associated with the field and armature remain the same.

The torque can be said to be the cross product between the two force vectors. 

This gives us the term of Torque/Ampere

Regarding losses, there are no losses in the stator as there is no flux changes, meaning no [[EMI]] happens and no Eddy current




# Classification of DC Machines

1) Separately excited dc machine
2) dc shunt machine
3) dc series machine
4) DC compound machine

![[Pasted image 20241115025532.png]]


# [[Modelling Circuits]] of DC Machine

![[Pasted image 20241025091841.png]]

$$P_{m}= E_{b}I_{a}-P_{F+W}$$

$E_{B}I_{A}$ is all the energy that can go in mechanical form.

$$E_{b}=back\space emf=K\Phi \omega$$

$$T = K\Phi I_{a}$$

Where $\Phi$ is the flux through the armature windings.

The closer the back emf is to the terminal voltage is, the better. This is because there'll be less current drawn. If same work can be done in less current, we'd prefer that.

# Magnetic Field in DC Motor

Flux diverges (this phenomenon is called [[Mechanics of Dielectrics#Fringing Fields|fringing]]), where the flux diverges due to going from one material to another with different permeabilities

The magnetic flux is the same in the air gap and the rotor coil, however du to fringing, the flux density is less in the air gap as it spreads over a larger cross section.

# Torque of Machine

A simple question to ask is why does the speed of the machine stay constant? The answer is simple, the torque developed by the machine is the same as the torque needed by the load.

$$\underbrace{T}_{Motor \space Torque} = {T_{Load}} +\underbrace{J\frac{d\omega}{dt}}_{moment-of-inertia} + \underbrace{B\omega}_{damping-coefficient}$$

$$\% \eta_{motor}=\frac{P_{m}}{P_{e}} = \frac{E_{b}I_{a}-P_{F+W}}{VI_{armature}+V_{field}I_{field}}$$
$$\% \eta_{generator} = \frac{P_{e}}{P_{m}} = \frac{VI_{a}}{T_{in}W}$$

Armature [[Induction]] hasn't been included as it's valu is very less.


![[Pasted image 20241115221108.png]]




## Terminal Characteristics of Motor

![[Pasted image 20241115033431.png]]
- Synchronous Motor ($speed = \frac{120f}{P}$)
- DC Machine/Induction Motor/DC Shunt Machine ($T \propto I$)
- DC Series Motor ($T \propto I^{2}$)

## Torque Capability

![[WhatsApp Image 2024-11-01 at 09.36.01_073eda1d.jpg]]

Rated speed is the speed reached when the machine has rated current and rated voltage. Over rated speed, more current flows in than which the machine can handle.

Until base speed, the flux is constant.

To shift the operating point, the air flux gets changed

### Flux Weakening

![[WhatsApp Image 2024-11-01 at 09.52.10_82998bfd.jpg]]

The sequence is as follows

1) Load increases, so this is communicated as increase in flux
2) Increase in flux is matched by increase in current
3) Torque increases
4) Eventually, $\frac{d\omega}{dt} \rightarrow 0$



# Why DC Machines aren't used?
#application 


Maintenance of DC Machine is incredibly hard, mainly because when the commutator switches around, it causes a spark, which forms an oxide layer.

To rectify this, power electronics allows us to modify the frequency.

# Armature Reaction

![[Pasted image 20241121013119.png]]
# EMF Relation with Windings



$$E= \frac{p\phi NZ}{60A} = k \Phi \omega_{m}$$

Where 

Z is number of conductors

N is the speed in RPM

P is number of poles

$\Phi$ is flux per pole

A is the winding (number of parallel paths)

#elab 
There are 2 types of winding, wave and lap.

In wave winding, $A = 2$

In lap winding, $A = pole$

| **Lap Winding**                                                                                                    | **Wave Winding**                                                                                                         |
| ------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------ |
| The lap winding can be defined as a coil which can be lap back toward the succeeding coil.                         | The wave winding can be defined as the loop of the winding can form the signal shape.                                    |
| The connection of the lap winding is, the armature coil end is connected to the nearby section on the commutators. | The connection of the wave winding is, the armature coil end is connected to commutator sections at some distance apart. |
| The numbers of the parallel path are equal to the total of number poles.                                           | The number of parallel paths is equal to two.                                                                            |
| Another name of lap winding is **multiple winding** otherwise **Parallel Winding**                                 | Another name of wave winding is **Series Winding** otherwise Two-circuit                                                 |
| The e.m.f of lap winding is Less                                                                                   | The e.m.f of wave winding is More                                                                                        |
| The no. of brushes in lap winding is Equivalent to the no. of parallel paths.                                      | The no. of brushes in wave winding is Equivalent toTwo                                                                   |
| The types of lap winding are **Simplex lap winding** & Duplex lap winding.                                         | The types of wave winding are **Progressive & Retrogressive**                                                            |
| The efficiency of the lap winding is Less                                                                          | The efficiency of the wave winding is High                                                                               |
| The additional coil used in the lap winding is Equalizer Ring                                                      | The additional coil used in the wave winding is Dummy coil                                                               |
| The winding cost of the lap winding is High                                                                        | The winding cost of the wave winding is Low                                                                              |
| The **lap winding used for** high current, low voltage machines.                                                   | The **applications of wave winding** include low current and high voltage machines.                                      |

![[Pasted image 20241125224620.png]]




