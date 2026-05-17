A good amplifier has the following properties

1) It should multiply the signal with a constant value; if the input is $V(\omega t + \phi)$, the output will be $AV(\omega t + \phi)$
	1) IE, the amplification is independent of the signal strength, the frequency or the phase
2) It should have no distortion
		#elab 
	1) To check for distortion, one can either overlap the input and output so that their peaks and nodes are coincident on the time axis
	2) The better way to is to analyze in the frequency domain, the the constituent frequencies will overlap, but will have different strengths
4) Ideally, there should be no phase difference between the input and output

# Amplification

If the constant of  amplification is constant, that necessitates that the system is instantaneous, ie, no addition of [[Phase#Phase|Phase]]   

If we made a graph of the Output and Input at any given point, we would get a straight line that passes through the origin, with slope corresponding to the constant of amplification

# dB gain

Voltage gain in dB = $20 \space log_{10} (\frac {V_o}{V_i})$ = $20 \space log_{10} |A_v|$

Current gain in dB = $20 \space log_{10} (\frac {I_o}{I_i})$ = $20 \space log_{10} |A_i|$

[[Power]] gain in dB = $10 \space log_{10} |A_p|$

Negative gain $\neq$ attenuation/loss

However, negative dB gain = attenuation/loss

#elab 
Negative gain refers to a [[Phase|Phase]] shift, ie, flipping the signal

# The word 'Within'

In accordance to [[Basics of Electrical Engineering#Tellegen's Theorem|Tellegen's Theorem]], the amplifier's input range **cannot exceed** the power supply's value.

The word within does a lot of heavy lifting. It cuts the power supply's range by $X$ from sides.

Say the power source gives an input of $V_{o}$ and the amplifier works in $X$ WITHIN the given range, then the input range that the amplifier is willing to accept is $\frac{V_{o} - X}{Gain \space of \space Amp}$
 
![[Pasted image 20240211171713.png]]

# Amplifier Saturation
![[Pasted image 20240207122054.png]]

To optimally use [[Amplifier]], we can add biasing in the form of DC Current source.

What this does 

$i_{c}(t) = I_{DC} + i_{ac}(t)$

This shifts the input to the optimal position for amplification.

$Quiescent \space Point = \frac {dV_{o}}{dV_{I}}$ 


To remove the DC input, we use a coupling [[Capacitance]]