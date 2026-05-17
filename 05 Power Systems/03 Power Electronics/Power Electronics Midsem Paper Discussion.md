# Reverse Recovery in [[Power Diode]]

The current begins to peak, after which, the current starts decrease. This is because the [[Charge Carriers]] have been exhausted, and the [[Junction]] starts to regain its reverse recovery period.

This reverse recovery period determines the maximum switching speed

# Single Phase vs Three Phase


| Single Phase | Three Phase                                                                       |
| ------------ | --------------------------------------------------------------------------------- |
|              | At higher power ratings, the power ratio of the 3 phase converters is better      |
|              | There is smooth DC operation and better voltage regulation                        |
|              | For constant DC current applications, the input power factor in 3-phase is higher |

# [[Switch]]

A switch will never be rated for [[Power]], since it will never have both current and voltage across it as non-zero

# Power dissipated across load

![[Pasted image 20251006102746.png]]

We should not be using average voltage in this question because the DC voltage will not consider the harmonics caused by the [[Thyristor]]

# Isolation 

Re-read on isolation and why its needed
![[Pasted image 20251006103658.png]]


# Converting over to inverter mode from rectifier mode of a phase-controlled converter

![[Pasted image 20251006103843.png]]

# [[Protection Circuit]]

Whenever we are calculating, we must take the highest input voltage and treat it as DC

#elab This is because for the snubber circuit, it operates on much faster timescales, making it so that we can treat it as max.

Also, ignore the protection circuit when dealing with the power transfer. The protection circuit isn't supposed to interfere with the 