In [[Instrumentation]], there are effectively 4 levels of communication

- Field
- Control
- Operations
- Enterprise

# Field

This level comprises of the sensors and actuators, which deal with the output end of the [[Controller]]

There are 2 types of instruments

- Spot Measurement
	- They will work on limits, checking if a process variable is in or out of a given limit
	- For [[Data Signal Handling]], needs appropriate I/O card, relay, etc
- Continuous Measurement
	- These deliver a standard instrumentation signal based on the process variable
	- Fieldbus instruments deliver digital equivalent of measured current signal over the fieldbus
- Actuators will be initiating an action based on the received signal

# Control Level

The signals from the field are processed and the commands to the actuators are generated.

Usually, a PLC is used to act upon the input signals.

They operate on Ladder Logic and are sequential. If we want to do many tasks all after another, we should use a PLC.

There are alternatives to the control operators

- PCS: Process [[Control System]]
	- This is a mainframe computer
	- It can perform several tasks together
	- Cannot handle conventional signals, must be fed via gateways on control level [[Bus]]
- DCS: Distributed Control System
	- Here, intelligence is distributed
	- Best when there are separate control loops, which are individually independent, but need to work in tandem

# Operation Level

This no longer deals with individual signals, but the collection of plant data is dealt with. This is the last level that exerts control over the process.

Data is directly obtained from Field or SCADA

Signals are registered in the following way
- Daily Log
- Alarm History
- Trend Visualisation

This also manages the asset management programs.

This collects the fieldbus device process and status data at specific intervals, rather than continuously

Finally, this allows the configuration of the devices, like

- Plant Documentation
- Maintenance
- Calibration Scheduling

# Enterprise Level

This deal with giving data to the business administration world, which is key for production planning, ordering and billing of materials

It uses standard office networks.

Cannot supply individual information, eg, amount of liquid pumped in a day

# Network Basics

There needs to be a standard protocol for communication between at the top levels of the [[Control System]] . There needs to be a common model for handling communication.

ISO-OSI (open system interconnection) reference model acts as the central pillar of all network standards.

It aims to bring uniformity and transparency. The model is applicable to all network devices across al levels of the communication hierarchy

It is made of the following levels

- Physical
- Data Link
- Network
- Transport
- Session (not used)
- Presentation (not used)
- Application

These levels act as the layers between the fieldbus user and the medium

Layers 1-4 serve the network and transport the data to the network

Layers 5-7 serve the application, and handle data presentation in an understandable manner to the network user 

Session and presentation layers have now been packaged into the software directly.

# Physical Layer

This deals with how [[Signals]] are placed on and carried over the network.

The important aspects of the physical layer are

- Cables
- Network Topology
- Electronics residing in fieldbus devices

## Cabling

This is the backbone of all networks, and is responsible for the transmission. 

There are three types of cables seen at the field level

- Unshielded Twisted Pair
	- These are two or more twisted pairs of copper conductors
	- Mostly used for ethernet networks
	- Recommended for 100M[[Bits]]/sec
- Shielded Twisted Pair
	- Shielding is done to protect the signal from [[EMWave]] interference
	- Recommended for fieldbuses
- Coaxial Cable
	- Solid central conductor separated + insulating medium + shield + jacket
	- It is quite expensive, it is used in computer systems operating at higher levels

#elab  Why is twisting done?

Twisting is done to cancel out [[Induction]]

Higher level connection is done by

- Fibre optics
	- Used for ethernet, PROFIBUS, FOUNDATION Fieldbus
	- Transmission is at much higher rates and over much longer distances than Cu cables
	- Immune to electromagnetic interference
- Wireless
	- Not realisable at the field level
	- It has applications in connecting to remote networks

## Topology

The network topology describes how the devices in the network are connected to each other. Think of it as a [[Graph]]

- Star Topology
	- Here, we have a central device to all the peripherals. 
	- Controls access to the network
	- If the central device fails, the network fails
	- The size of the network is limited by the number of connections to the central controller
	- USB interface
- Ring Topology
	- All devices are connected in a physical ring
	- Decentralised control is required and access rights are passed from device to device. Here, the flexibility is high
	- If a line fails, the network fails
		- However, this is can be easily circumvented by using relays
	- While there is no logical limit on the size of the ring, we need to understand that more devices means that data will take more time to reach the intended location
	- An interference freeline would be needed, usually coax cable
- [[Bus]] Topology
	- All devices are connected directly or via spurs to a physical line
	- Both centralised and decentralised control is possible 
	- Failure of individual devices doesn't affect the network
	- Coax cable is strongly preferred
- Tree Topology
	- Tree is a mix of bus and star configuration
	- PROFIBUS and FOUNDATION fieldbus applications

## Transmission Interface

In order for sensors to communicate with each other, all devices must use the same interface, and as such, it will be a part of a fieldbus specification

There are 2 main variations
- RS-232
	- Shorter connections
	- Used in star configuration
	- Connects upto 2 devices
	- People prefer 9 pin connections
- RS-485
	- Longer connections
	- 1200 m Copper
	- 100 m (max rate of 12)
	- Connects upto 32 devices

# Data Link

This provides the tools necessary for two or more devices to establish and remain in communication

Fault free transmission of [[Bits]] stream over the network.

We can assign priority to certain bits, which we can be given to crucial intel in plants and for [[controller]] applications

There are two types of communication
- Centralised bus control
	- Here, there is a fixed master
	- Master alone possesses the continuous right to transmit 
	- To increase efficiency, the protocol is kept as simple as possible
	- MODBUS, PROFIBUS use the master slave method
- Decentralised bus control
	- Here, any device can take control of the system
	- The right to transmit is organised by a central controller, the so called bus arbitrator
	- If different frequencies are required, the same device can appear more than once
	- Arbitration can be one in 3 ways
		- Daisy chain
			- Here, there are 3 lines, bus grant, bus request and bus busy
			- Device checks if the bus is busy
			- If not busy, device sends bus request to master
			- Bus Master activates the bus grant
			- This is simple as it only has 3 lines
			- However, there is hard-wared priority and poor fault tolerance
		- Polling
			- Here, we have bus busy and bus request, like the daisy chain; however, we also have a polling line, which acts like a [[MUX]]
			- Here, the device will check if the bus is busy
			- If not busy, the device will send bus request to the master
			- The master will poll the devices and check who made the request
			- There is no hardware priority as well as having much better fault tolerance
			- Extra polling lines are requires, as well as delay in the polling process
		- Independent Request
			- Here, there is one bus busy line, but devoted request and grant lines
			- It is much faster than polling, as well as the possibility of allotting dynamic priority
			- However, there are many lines for each device

[[CSMA]]/CA is used so that data packets aren't missed in collision

# Network Priority

## Internet Protocol

IP's how the internet forwards data packets. It treats each data packet independently. This means that each packet contains complete addressing details.

The contents of the packet are not checked for transmission errors, only the IP header is checked. 

IP also provides several optional features:

- Source Routing: Allow the packet's sender to set requirements on the path it takes through the network
- Record Route: To trace the route the packet takes and to label the packet with security features

The network layer is
- It is responsible for data routing
- Finds a suitable route when transport layer demands a connection A,B
- Ensures that the network is not overloaded
- In case of intermediate networks to be used, the data is store before it is transferred over the network

# Transport Layer

- Responsible for the interference-free transport of data via the various routes and networks connecting any two communicating units
- Sets up several logical channels and chops long information strings into small packets
- It reassembles the packets into the original string
- Orders the data if not received in sequence

## Transport Protocols

- Transmission control protocol (TCP)
	- Runs on top of IP
	- Enables two hosts to establish a connection
	- Guarantees delivery of the data and order of the data packets
- User datagram protocol (UDP)
	- Runs on top of IP
	- Works on best-effort
	- Provides very few error recovery measures
	- Used for broadcast

# Application Layer

It defines the services supported by the network
- Read and write commands
- Program management functions
- Network synchronisation
- Addressing
- Up and downloading data
- Virtual device images

# Fieldbus protocols

At fieldbus level
- A bus with moderate transmission rates was to offer device power and be suitable for use in hazardous locations, not in control panels
- H1, or hunk 1, refers to the work package
- H2, or hunk 2, refers to the control level, requiring faster transmission rates, no bus power and no requirement for the use in hazardous locations

# AS-i

Actuator sensor interface

- Factory automation bus
- Simple binary sensor and actuators operating in safe areas
- PLC/PC is connected to AS-i bus using appropriate interface card
- Connected to a control network via a gateway and [[MUX]] acting as a  master

# HART
Highway Addressable Remote Transmitter
- A smart protocol
- Information is transferred point-to-point
- HART is best for handling analog [[Signals]], as it superimposes a digital signal on a standard 4-20 mA
- Allows multi-drop bus structure (at the expense of conventional output)
- Communication is at 1200 bits/s, which is too slow for closed loop control, but adequate for performing interrogation using a handheld tool
- For control applications, analog 4-20mA is used
- Transmitters are typically wired in a point-to-point fashion
- Multi-dropping up to 15 transmitters on the same pair of wires is possible

HART has 3 classes of command codes

- Universal: Must be able to process commands
- Common Practise: Commands are not mandatory
- Device Specific: Commands with the same designation may have different meanings from device to device

# PROFIBUS

There are 2 types of profibus

- PROFIBUS DP: Decentralised Periphery
- PROFIBUS PA: Process Automation


Cycle time depends on 
- Number of devices in the network
- Number of outputs being scanned

Total cycle time = (cycle times of the field devices) + (Internal PLC cycle time) + (PROFIBUS DP system reaction time)

The current is a massive limitation on the cycle time

- field device is H1
- PLC cycle is H2

# Difference between MOD and FIELD


| MODBUS                                                                              | FIELDBUS                                                                                                                       |
| ----------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------ |
| It enables communication between many devices associated to the similar network     | FIELDBUS is a system of industrial network for real time circulated control                                                    |
| MODBUS is frequently used to join a supervisory computer with a RTU in SCADA system | Fieldbus runs on a structure of network which characteristically lets network topologies of ring, daisy, branch, star and tree |

# Middleware Protocols

Middleware is mostly attached to applications, These protocols are different from application level protocols and often replace session and presentation layers. In fact, sometimes transport layer is also included here.
