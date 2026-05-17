# GPIO

GPIO, or General Purpose I/O are pins that can be configured into many options, such as
- OUTPUT
- [[Resistor Network|PUN or PDN]]
- Floating



# Protection

While making an integrated circuit, it is important that we protect the circuit from very high voltages and very quick transient, similar to [[Protection Circuit]]

This arrangement needs to work even if the device isn't powered up 

We will use [[Diode]]s to pull the current along with a clamp rail.

## Designing the clamp

The [[Common Diode Circuits#Clamper|clamper]] must not turn on if the input voltage is between the supply rails. However, at the same time, it also must turn on in case of very fast transients.

The clamping action must be non-destructive.

Typically speaking, we use field [[Transistor]] to protect the device.

Here, the gate and the drain are connected to VDD, and the source is connected to the GROUND

The structure is very similar to a [[Thyristor]]

![[Pasted image 20260222034213.png]]

![[Pasted image 20260222034130.png]]

By controlling the spacing of the wells, we can control the resistance and the gain of the device.

The NPN is horizontal, while the PNP is vertical

### Latch-Up Operation

This structure forms a positive [[Feedback]] loop

Basically, current will start flowing through one transistor, and then it will be amplified, before being amplified through the other transistor.

The clamping occurs when the product of the amplification factors is greater than 1

## Voltage level translation

We will use CVSL structure, using [[Dual Rail Logic]]

Suppose we are working at high VDD, and the input is at low VDD, I can rectify this easily 

![[Pasted image 20260222034109.png]]
  
## [[Noise]] at the inputs

We can use the [[Comparator|specialised inverter]]

# Output Drivers

These are required to drive loads that are much larger than those seen inside the chip, ie, using [[Logical Effort]]

# Bi-Directional IO
![[Pasted image 20260222033853.png]]


