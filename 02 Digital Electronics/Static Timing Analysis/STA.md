This relates with timing issues seen in [[Flip Flops]].

A common situation where this pops up is when the D and CLK [[Signals]] both change at the clockedge.

There are 2 important terms:

1. Setup Time
	- The minimum amount of time before the clock's active edge that the data must be stable for it to be latched by the flip flop
2. Hold Time
	- The minimum amount of time after the clock's active edge that the data must be stable for 

If the Data signal changes during the setup/hold time, that constitutes a timing violation.

# Why STA occurs?

## Latch Level Analysis
Using [[CMOS Design#Transmission Gate|transmission gates]] and [[Logic Gates#NOT|NOT gates]], we can represent latches as such

![[Pasted image 20250608184220.png]]
![[Pasted image 20250608193901.png]]

## Flip Flop Level Analysis

![[Pasted image 20250608200031.png]]
![[Pasted image 20250608200113.png]]

## Physical Meaning of Setup and Hold Time


![[Pasted image 20250608200248.png]]
For data to be be stable at X, it must have arrived from D. Since the data takes some time to travel, it must be stable for that travel time.


![[Pasted image 20250608200524.png]]

When the transmission gates switch modes, there is a time when the D node's data can pass through directly. If the D node's data changes in this time, this can cause a violation.
### Negative Hold Time

Hold time can be defined as $$\text{Transmission Gate Delay - Inverter Delay}$$
We can have negative hold time if the inverter delay is more than the transmission gate delay

#elab 
This is not against the concept of setup time, as the inverter delay makes sure that the signal change doesn't enter the latching circuit beforehand

# Maximum Operating Clock Frequency
aka Setup Analysis

In ideal conditions, we make the following assumptions

- Clock is ideal, and there are no delays in the clock path
- Zero Clock to Q delay
- No setup or hold delay

The clock time period has to be greater than the time delay of the combinational circuit, ie, the combinational output needs to be stable and arrive before the clock cycles back

Basically, the data arrival time needs to be less than the data required time

$$ \underbrace{T(C2Q)}_{\text{from 1st FF}} + T_{\text{comb}} < T_{skew} - \underbrace{T_{setup}}_{\text{from 2nd FF}}+T_{\text{clk}}$$

This leads us to define 2 terms

1. Clock Slack
	- Data Required Time - Data Arrival Time, this should be $\geq 0$ for timing to be safe
2. Clock Skew
	- The difference between the clocks 

# Hold Analysis

Basically, this is concerned with data that is currently at the capture flop, and that data should be stable, and not corrupted by data that comes there afterwards.

Data Arrival Time > Data Required Time

$$\text{T(C2Q)}+T_{\text{comb}} > T_{\text{skew}} + T_{\text{hold}}$$

#caveat 
Setup Analysis deals with 2 consecutive clockedges, while hold analysis deals with the same clockedge.

$T_{\text{setup}}$ is before the 2nd clockedge, while $T_{\text{hold}}$ is after the clockedge



