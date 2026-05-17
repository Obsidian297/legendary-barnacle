

As mentioned in [[CMOS Analog IC Design]], there are a few ways to implement the [[Capacitance]]


- [[MOSCAP]]
	- This is implemented by shorting the Body, Source and Drain of a MOS
	- These are not used for precise purposes
- MIMCAP
	- This offers a lot of precision and takes much less area
	- This is fabricated using a special additional metal layer which is put on top
	- There are some fabrication tech that allow device fabrication under the MIMCAP
	- This typically offers 1fF/um^2
- MOMCAP
- Metal Trench
- Fringe


While designing a cap, we look at [[Noise in Analog Design]], which for capacitors comes out to $\sqrt{ \frac{KT}{C} }$

Larger capacitors are less prone to random mis[[Matching]]

Let's say that the variation in capacitor is $C(1+\epsilon)$, where
- $C$ is the ideal value
- $\epsilon$ is the error

When look at the ratio and then apply [[Binomial Theorem]], we see the mismatch error comes out to $1+e_{1} + e_{2}$

There are two boundaries we need to think about while handling caps
- Thermal noise limit 
- Process limit

Due to the process variations, we often need to make larger caps, which make design changes from the driver side and [[Power]] consumption side

# Variability in MIMCAP

- Larger caps are more resistant to the process corners

# Arraying

There is a point where the systematic effects overpower the random effects due to [[Lithography]]

Think of a large capacitor of value $40pF$, this will be a square of side $200\mu m$

This is a massive size, and because of this, we see that different parts of the capacitor will see different [[Temperature]] due to the [[Power]] losses of the circuits around the cap, since the [[Dielectrics]] are temperature dependent 

# Routing

All the splits that we make for switching portions need to be [[Interconnect]]ed.

However, these interconnects will have mismatch, and this causes dips in performance.




# Guidelines for capacitor matching

- Use identical square geometry