This is another [[Communication Protocol]]. It stands for Inter-Integrated Communication

Unlike [[SPI]], it only has 2 wires, 1 for the data (SDA) , other for the clock (SCL)

This uses a [[MOSFET]] and a [[Resistor Network|PUN]] to pull the line high.
![[Pasted image 20260428061007.png]]

Here are the features of I2C:
1. There can be many masters
	1. There is a physical limit here, which is either
		1. Limited by the address space
		2. [[Capacitance]] of the [[Bus]] cannot exceed 400pF
2. Voltage levels can be different, the devices just need to tolerate the different voltages
	1. This works because all the devices just pull the voltage down, meaning that they are able to make the clock
3. Master can act as both master and slave
4. It is great for measuring slow changes in the physical world
5. It has limited speed and range, making it unsuitable for high-bandwidth data transfer and long distance communication
	1. Data is transferred at rates of up to 100kbit/s
	2. However, recent versions can support up to 3.4Mbit/s
6. All devices drive the bus lines using open drain drivers

The two golden rules of I2C are
1. When SCL is low, SDA can change. However, if SCL is high, SDA must not change (except during START + STOP)
	1. START: SDA goes HIGH to LOW, while SCL is HIGH
	2. STOP: SDA goes LOW to HIGH, while SCL is HIGH
2. Master always controls the SCL

## Transfer Protocol 

1. In the idle state, both SDA and SCL are both high
2. The start condition happens when a node pulls SDA low and then pulls SCL low. This claims the bus and prevents any other node from taking control of the bus
3. After this, the slave address is sent, 
4. Once the address is sent, a bit is used to indicate whether read or write is to take place
	1. If it is followed by a 0, indicating that the MASTER is the talker and the SLAVE is the listener
		1. Now, if the receiver pulls the bus down, it is considered an acknowledgement
		2. Else, it's a NACK
	2. Else, MASTER is listening
5. After this, data is sent, which is 8 [[Bits]] long. After each data bit, there must be an acknowledgement bit
	1. As long as the stop condition isn't initiated, the data can kept be sent
	2. After reading the last bit, the MASTER will send the Nack signal to stop the slave from transmitting further
6. Then to stop, SCL goes high, and then SDA goes high, unambiguously setting the STOP condition


## Using 10 bit Address

If the system wants to use 10 bit address:

1) 2 frames are used to signal the address
2) `11110` is used in the first frame to show that 10 bit address mode is used
3) The first frame contains `11110XXY`, where XX are MSB of address and Y is the read/write bit
4) The second byte contains the remaining 8 bits

## Clock Stretching

The slave can hold the SCL line low for additional time. This is useful in being able to process the data.

The master is required to hold the line low for at least $4\mu s$

## Arbitration

In multi-master configuration, all masters monitor the bus for start and stop events and intervene only when the bus is idle.

No clashes will occur while a master is sending information. However, it could happen once that master stops and two others want to talk. To overcome this, use arbitration.

If one transmitter sets SDA to 1, but another sets it to 0, SDA will be at 0. The first master needs to relinquish bus access. This means that the master talking to the slave with the lower bus address will win out in arbitration. 

If they are talking to the same slave, then the data trumps out, the master sending the data with lower value first wins.



# Implementation

While implementing I2C, it is important to have [[Resistor Network|PUN]] setting up the voltages

We need each line to have an open drain driver

![[Pasted image 20260428061403.png]]

- Each driver has only a pull down transistor
- The bus can only be HIGH if all the drivers are OFF
- Any device can pull down the bus