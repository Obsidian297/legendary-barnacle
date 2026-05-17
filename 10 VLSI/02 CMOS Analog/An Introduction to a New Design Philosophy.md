#talk 

The talk is hosted by Dr Hayeez from Green PMU Semi
# Analysis vs Design

In analysis, the circuit ill be given, and the design sizes and current will be given. We will be asked to do the [[Small Signal Modelling for MOSFET]]

However, in the industry, we aim for design, where the specifications will be given.

This means that the designer needs to figure out the optimal architecture, the biasing currents and the device dimensions

# Square Law

The speaker begins by talking about the square law describing the [[MOSFET]]'s current

However, this equation only really holds for large MOS.

Basically, as technology progresses, [[Small Dimension Effects]] start playing a larger role, such as velocity saturation and DIBL. 

When taking a look at the MOS' current in the log scale, we see that the MOS acts like a bad [[Transistor]]

Basically, current is always ON.'

To model this, we look at [[MOSCAP#Weak Inversion|Weak Inversion]] relations

The square law is helpful for solving circuits, small signal analysis

However, it is not helpful for finding the device parameters

Now, this raises a very obvious problem:
 - We solve the circuit using the square law 
 - However, we simulate using BSIM
 - Clearly, our specifications won't match

This leads designers to go toward a "spice monkey" 

So, we must change our approach
- Instead of using square law models, we can refer to design charts and design accordingly

# gm/ID Based Design

This is a design idea that has been looked upon for a long time (check the paper)

## Why gm/ID?

This strongly relates to the performance of the analog circuits.

This gives a clear idea of the region of the device based on the overdrive voltage.

## Figures of Merit

- Transconductance Efficiency $\frac{gm}{Id}$
- Transit Frequency $\frac{gm}{Cgg}$
- Intrinsic Gain $gm\times r_{0}$

Above 3 are very important to this design philosophy

Some other FoM are

- Current Density $\frac{I_{D}}{W}$
- Extrinsic [[Capacitance]] ratio $\frac{Cgd}{Cgg}$ and $\frac{C{ds}}{Cgg}$


## Applications

Looking at transit frequency (basically [[Analog Frequency Response]]) vs gm/id, we see that as the gm/id increases, the bandwidth sharply decreases

Looking at the intrinsic gain, we see how gm/id is proportional to the gain

Looking at current density, we see that larger gm/id, we see 

## Design Tradeoff

We see that while varying $V_{ov}$, the gm/id and transit frequency vary in opposite ways

As seen from above, the gm/id is proportional to gain, so this is just an indirect way to relate to the gain bandwidth

We see that the system behaves optimally in moderate inversion

# Making the database 

We will characterise the device in a very specific way, giving us the relevant figures

Now, using a wide set of tools, like [[Machine Learning]], [[Python]] etc, we will create tables

# Generic Design Flow

1. Make the table for the given [[Electronic Device]]
2. Based on the specific gain, bandwidth, [[Stability]] etc concerns, design the system

# When to use Gm/Id?

This is not a method to understand how the circuit works. 

We need to know when to use this method vs when to use the square law, this will make us better designers.

The square law helps us to get insight into how the circuit actually works

The major advantage of Gm/Id is that it is applicable over a wide range of $V_{ov}$



