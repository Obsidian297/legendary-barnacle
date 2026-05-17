This is a form of [[Communication Protocol]]. It stands for Synchronous Communication Interface. Its max speed is 10Mbps.

This operates in a Master/Slave configuration, similar to [[Flip Flops]]

It has a four wire interface:
1. MOSI
	- Master Out, Slave In: Output from the master is serially sent to the slave
2. MISO
	- Master In, Slave Out: Output from the slave is serially sent to the master
3. Sclk
	- Serial Clock: This is the clock that will be used to synchronise the data
4. SS
	- Slave Select: This line allows the master to choose which slave it will communicate with, think of [[Communication Hierarchy#Data Link|this]]

Slaves are connected in parallel to the DATA AND CLK lines

To handle large number of slaves, we can use [[Decoder]]

# Transmission

- The master and slave talk to each other simultaneously due to the presence of MISO/MOSI lines
- If the master just wants to read, then it will leave stale data


# SPI Modes

- CPOL: This refers which is the resting/inactive value on the Sclk line
- CPHA: This refers to the timing when the data changes, is the transfer of data posedge or negedge

The output side must hold the data steady till the next leading edge. 

Typically, the mode of operation is represented as `d{CPOL CPHA}`



# Network Configurations

1. Independent Slave Configuration
	1. Here, first three wires are the same, but a separate slave select line is used for each slave
2. Daisy Chain
	1. Here, data moves from one device to another, shuffling the data from Master to Slave-1 and so on


# [[Embedded System]] Configuration

Using [[ARM ISA]], we can configure it as follows

1. Enable CLK to the SPI module, which is connected to the APBx clock
	1. APB1 controls SPI2, 3
	2. APB2 controls SPI1,4
2. SPI_CR1 
	1. DFF sets the frame format
	2. SPE enable SPI
	3. MSTR sets the master
	4. BR sets the Baud Rate
3. SPI_CR2 handles the [[Interrupt]] errors
	1. TXEIE is used when the transmit buffer is empty, indicating that new data can be sent
	2. RXNEIE is used when the receive buffer is not empty
	3. FRF is used to set the communication frame format
	4. ERRIE is used to enable interrupt when SPI error occurs, such as
		1. OVR is overrun error
		2. MODF is configuration conflict
4. SPI Status Flag
	1. TXE is when the transmit buffer is empty
	2. RXNE is when the receive buffer is not empty
	3. OVR is the overrun error
	4. FR is when the frame format is mismatched




