This is an effect seen in inverting [[Amplifier]]

This occurs when [[Capacitance]] is put across an amplifier.

From the input side, I am trying to charge it. However, it's not as simple as it could be, since if I'm putting charge on it by increasing the voltage by $V$, the inverting amplifier will put $-AV$ on the other side.

![[Pasted image 20250902155910.png|700]]

#caveat 
This theorem isn't that reliable when it comes to analysing [[MOSFET Amplifier|Common Drain]] or other [[Feedback#Buffer|Buffer]] circuits

# Miller Zero

Miller zero adds a RHP zero, which adds gain and decreases the [[Phase]]

To shift this to the LHP/infinity, add a resistor of valu $\frac{1}{gm}$ in series
# Creating negative resistance

If the [[Amplifier]]'s gain is positive, and there is an impedance across it, by using the Miller's effect, we get a negative impedance.

#caveat This talk about negative impedance leads to two important points:
1) A negative capacitance is an active device, instead of losing voltage as it discharges, it'll increase. It's interesting to note that the [[RC Circuit]] [[Response]] is [[Stability|unstable]], due to the RHP pole
2) Negative capacitance is helpful in terminating data [[Bus]] as it improves the [[Switch]]ing speed
https://ieeexplore.ieee.org/document/1052395



