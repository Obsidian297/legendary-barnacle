#comeback https://www.e-switch.com/news-events/blog/switches-simplified/what-does-make-before-break-mean-shorting-vs-non-shorting/

This is a [[Mixed IC Design]] that is used to drive [[MOSFET]] as a [[Switch]]

Essentially, we will take the output from a [[Pulse Width Modulation]] circuit, feed it to the [[Power]] MOS. We will feed the pulses through an [[Inverter]]

The main issue is du to [[Logical Effort]], the large size of the pass transistors will cause a lot of delay due to the gate [[Capacitance]]

Another major issu is the [[Buck Converter IC#Losses in Buck Converter|Dead Time]].

To fix the dead time, we can add a resistor between the two MOS. Refer to [[Elmore Delay]], the addition of the resistor causes a delay between their ON times. The resistor gives us a mechanism to control the delay

We will add this resistor in both the power stage and the stage before, since they are large.

Another change that we could do is use [[Feedback]] using logic. Essentially, by cross-coupling the PMOS and NMOS drivers, we can add a delay in when the power MOS go from ON to OFF

There are two advantages of this:
- There is never a direct path from VDD to GND, which means that there will be no shoot through 
- We could combine the resistor method to act as additional protection

# Break Before Make

In this circuit, we use the following circuit

![[Pasted image 20260415105859.png]]

Here, the extra resistance increases the [[RC Circuit]] delay, making the dis/charge slower, allowing there to be deadtime

