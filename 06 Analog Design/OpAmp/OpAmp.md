OpAmps are called [[Differential Amplifier]]
# OpAmp Representations



![[Pasted image 20240228195529.png]]
OpAmp Circuit Representation


# Non/Inverting Pins

Inverting pins makes it so that the output is in opposite [[Phase#Phase|Phase]] as input
# OpAmp Golden Rules

Following are the golden rules of the OpAmp, with which, any OpAmp circuit can be solved using fundamentals

1) An op-amp draws no current into either input.
2) An op-amp will do anything it can to its output to ensure that its two inputs have the same voltage **provided that there is a feedback loop**
	1) This can be inferred from the fact that the OpAmp is a differential amplifier and that the gain of the OpAmp is $\infty$, meaning $V_{+} - V_{-} = \frac{V_{o}}{A} = 0$, ie, the voltages of the two two input terminals are equal.


![[Pasted image 20240327104353.png]]
Here is the schematic of the common OpAmp

The inverting pin adds a [[Phase|Phase]] of $180 \degree$ to the input signal, while the non inverting [[pin]] keeps the signal as is.

The gain of the opamp is near $\infty$ 

Below is the model of OpAmp

![[Pasted image 20240327111713.png]]

#caveat 
Say we have the following setup

![[Pasted image 20240327134545.png]]

We'd say, regardless of the resistor value, that a voltage of $5$ Volts has been applied to the inverting terminal of the OpAmp

# Slew Rate

This is the fastest change in the output voltage of an OpAmp

This rate of change is limited due to the [[Capacitance]] present inside the OpAmp, which can take finite amount of current

$$ SR = \frac{dv_{o}}{dt}|_{max} = \frac{i}{C}|_{max}$$

This tells us that the maximum signal that can be handled at a given frequency is $SR/\omega$

A good rule of thumb is that the product of the realised gain and the bandwidth is equal.

This is a large signal property
# Offset Voltage

This is the input voltage required to make $V_{out} = 0$ when we have shorted the input pins.

To counteract the offset voltage, you hook up pins 1 and 5 and connect them to a [[Open Circuits#Wirewound Potentiometer|potentiometer]], and then slowly vary the voltage so that the offset disappears

# OpAmp from [[Analog Design]]

There isn't a clear distinction between what an OpAmp begins and [[Differential Amplifier]] ends. However, the OpAmp will always have only one output terminal

Ideally, the gain is infinite, the input impedance is infinite, and the output impedance is 0
# Open Loop
OpAmp are [[Amplifier]] with near-infinite gain

Thus, without employing [[Feedback]], it is hard to control the output of the OpAmp

## Finite Gain

If the gain of the OpAmp is specified to be finite, then the closed loop OpAmp gain (a concept seen in [[Feedback]]) is calculated differently

Using opamp's golden rules, we obtain

$A(V_{+} - V_{-}) = V_{o}$ 

As inverting terminal is grounded: $V_{+} = 0$

$V_{-} = -\frac{V_{o}}{A}$ 

As 

![[Pasted image 20240328185021.png]]

To minimise the dependence of the closed loop gain on the open loop gain, the following relation must be filled

$1+ \frac{R_2}{R_{1}} << A$
# [[Analog Frequency Response]]

$$A(j\omega) = \frac{A_{o}}{1+\frac{j\omega}{\omega_{p}}}$$

$\omega_{p}= \frac{1}{R_{P}C_{P}}$


#comeback https://www.youtube.com/watch?v=e67WiJ6IPlQ
