# Batteries; Series or Parallel?

Batteries, when having the same phase, amplitude and frequency, ie, [[Electric Potential]] difference is 0, when connected in parallel, will have higher current.

Else, the other battery will be acting as a load, causing dip in voltage

Batteries when connected from positive to negative, will add up the voltage.

This understanding is helpful when we expand our system to represent a grid
# 3 [[Phase#Phase|Phase]] AC

To transfer electrical [[Power]], we use 3-phase AC, each wave shifted by $120 \degree$

In India, the sequence used is $R-Y-B$

Generators will generate 3 phases, where each phase will need to be connected to the same phase

#elab 
![[Pasted image 20240806093755.png]]
While I've added 3 voltage signals, and the sum is 0, it's incorrect.

We are supposed to add the power of the signals, not the voltage.

#elab 
3 phases are used as they deliver the best power per cost ratio.

More phases means more power delivered, but additional costs start ramping up.

#caveat 
2 phase supply has a $90\degree$ split.


## Why are we trying to balance load across multiple phases
#elab 

With multiple phases, we try our best to balance the [[AC|load]]

2 sockets has line and a neutral connection(these connections must be identical) , while 3-pin socket has line, neutral and ground connection.









# [[Transformer]]

Transformers play an important role in [[Power Transmission]] by minimising heat losses.

By increasing the voltage, we make the [[Power]] losses ($i^{2}r$) much smaller 

# Skin Effect
While we can transmit [[AC]], we still choose to transmit DC at very high voltages.

This is due to the Skin Effect.

Due to the changing magnetic flux, [[Motional EMF#Faraday's Law|EMF is induced]], causing eddy currents to be induced. [[Flux]] linkage is maximum at the centre of the conductor, and minimum at the skin of the conductor.

The central part of the wire has very high impedance, which means less current goes there.

![[Pasted image 20240913092511.png]]

![[Pasted image 20240913092601.png]]

Skin Depth refers to the depth at which the current stops flowing in the [[Conductor]]

Intuitively, the ideal way to conduct electricity is to keep the radius of the conductor to be a small as possible.

However, the power transmitted is very less in a smaller conductor.

Hence, stranding is done.
![[Pasted image 20240913093250.png]]
#elab 
The reason they are coiling up is due to transposition.


Thus, regarding [[AC]] power transmission:

1) Impedance is not uniform
2) As a result, current distribution is non uniform
3) Current density decreases exponentially

Thus, for distances over 500km, it makes sense to transmit high DC voltage

For high voltage transmission, [[Ground]] is not needed

# Standard Operating Voltages in India

- 1100 kV
- 765 kV
- 440 kV
- 220 kV
- 132 kV
- 33 kV
- 11 kV

#elab 
All of the operating voltages are multiples of 1.11. 

This is due to the [[AC#Form Factor|Form Factor]] (form factor shows up du to the fact that we use RMS valu of AC and average valu of DC, hence, form factor comes up as a comparison tool) and [[Core#Determining RMS value of induced EMF|the formula to how to derive induced EMF]]

In fact, the formula shouldn't be $4.44(factor)$, it should be $4 \times 1.11 \times (factor)$


