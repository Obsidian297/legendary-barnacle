# [[AC|Impedance]] [[Matching]]

This is one of the effects of [[Interconnect]]. 

There is an option to change the loading condition of the signal generator, either
- High Z
- 50 Ohm

Typically, High Z works just fine. However, when operating at high frequencies, we see that for matching purposes, High Z will cause many reflections.

Hence, we will switch to $50\ohm$. In this mode

## Why is 50$\ohm$ a thing?

This has to do with [[RFIC]]

Essentially, this is the free space impedance. 

The most common way to make an [[Interconnect]] is using a [[Communication Hierarchy|coaxial cable]]. When designing the interconnect for [[Antenna]] using the air [[Dielectrics]] design, we need to think of the tradeoffs between the breakdown voltage and the [[Power]] loss. 

The values come out between 77 and 36 ohms, the average of which is 50 ohms

