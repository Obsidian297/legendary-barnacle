![[Pasted image 20250627172349.png]]

# Types of MOSFET

![[Pasted image 20250629112655.png]]

Enhancement is called that because if you want it to give current, you need to enhance the amount of positive voltage.

# Important Terms

- Threshold Voltage
	- This is the voltage at which [[MOSCAP#Inversion|Inversion]] begins
- Saturation
	- This refers to when the charge carriers are at max speed and current is basically maxed out
- Pinch-off Voltage

# Applications

So far, we have learnt the 2 places where [[MOSFET]] are used

- [[Signals]]
	- These MOS are small in size
- [[Power]]
	- These MOS are very large in size, as seen from [[LDO Design]]

# Intuition

#comeback 
# Miller Plateau

The Miller plateau refers to the stage where the gate voltage of a MOSFET stagnates during its turn-on process

![[Pasted image 20260213174048.png]]

$t_{3}$ represents the Miller Plateau

The plateau occurs as Vds is falling towards saturation. During the transition time. Once the transistor saturates, gate voltage leaves its plateau and resumes a rise.

# [[Parasitics]]

Whenever we are dealing MOS as [[Switch]], we must include the body [[Diode]]

To draw the body diode, look at what the normal current flows and then draw the body diode to oppose the current.

#comeback Why does body diode exist?

# Polysilicon

Initially, aluminium was used. However, the [[MOSCAP]] is formed using polysilicon. This is due to two reasons
1. During the fabrication process, if the gate is misaligned, [[Modelling MOS' Capacitances|parasitic capacitance]] is formed due to the overlay of $Cgs, Cgd$. 
	1. $Cgd$ is dangerous du to being a [[Feedback]] [[Capacitance]], causing a reduction in the MOS' switching speed
2. After the [[Doping]] process, we need to do annealing, which is a high [[temperature]] process, which causes problems with Aluminium 
	1. Polysilicon avoids this issu altogether
3. Another reason is to change the work function by modulating the doping of the polysilicon
	1. As discussed in [[Currents in Semiconductor]], we see that doping can be used to control the resistivity of the polysilicon
	2. This is very important as the MOS size continue to decrease

Self aligned Gate Process is the best way to avoid the misalignment of the gate. This process requires usage of polysilicon. The gate oxide is used as a mask of the doping area, which prevents the 

