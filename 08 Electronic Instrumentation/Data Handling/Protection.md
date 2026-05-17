This deals with the safety of [[Signals]], like protocols. This deals with the supply side issues, since the standard [[Instrumentation]] signals are far too weak to cause hazards.

# General Background

Electricity can cause issues in the following ways

- Indirect
	- Fire
	- Explosion
- Direct
	- Supply side issues
	- [[Transformer]]'s secondary circuits can cause fire hazards

Safety depends on the following parts
- Enclosure of live parts
- Fuse or circuit breakers
- [[Ground]]

# NEMA Terminology

NEMA: National Electrical Manufacturers Association

## Type 1

This is for general purpose enclosure

- Prevents accidental contact with enclosed apparatus
- Indoors
- Protection against dust (not dust tight tho) , light, indirect splashing

## Type 2

A drip tight enclosure, like cooling rooms and laundries

- Indoors
- Exclude falling moisture or dirt

## Type 3

Weather Resistant enclosure

- Protection against weather hazards
- Outdoors

## Type 4

A watertight enclosure

- Meet hose test (pushing water through a 25mm dia and the water is flowing at 65 gallons/minute, from a distance not less than 3 meters, for 5 minutes, from splash given from any direction)
- Outdoors

## Type 5

A dust tight enclosure

- Gaskets to exclude dust
- Seen in steel and cement mills


## Type 6

Subject to submersion

- Seen in mines and manholes
- Pressure and time are important parameters

## Type 7

- This is for hazardous locations (groups A,B,C,D) , referring to gas and vapour

## Type 8

- This is an extension of Type 7, but it includes immersion in oil
## Type 9

- This is for hazardous locations (Group E, F, G), referring to dust
## Type 10

- This is for gassy coal mines
## Type 11

- This refers to immersion of apparatus in oil, acid or other corrosive fumes
## Type 12

- Excludes dust, lint, fibers, oil seepage, coolant seepage
- It is less tight than dust-tight

## Type 13

- Indoors to protect against lint, dust, seepage, external condensation, spraying of water, oil or coolant

# Further Classification

## Class

Class defines the physical form of the combustible material mixed with air

1) Gas or vapour
2) Dust
3) Fiber, such as textile flyings

## Group

The group subdivides the class

	A) Acetylene
	B) Hydrogen 
	C) Ethyl Ether vapour, ethylene
	D) Gasoline, propane

	E) Metal dust
	F) Carbon black, coal
	G) Flour starch, grain dust

There are 2 broad groups, 
- ABCD, which are vapours
- EFG, which are dust

## Division

Division 1: High [[Probability]] of producing an explosive or ignitable mixture under operating condition

Division 2: Low probability of death

# IP Terminology

IP, stands for instrument protection

The first numeral is about solid protection, specifically talking about the size, the second numeral is for liquid, specifically talking about the applied pressure of the water

As the number increases, the protection increases

![[Pasted image 20260207125008.png]]

Common IPs are

- IP20-42, for control room instruments
- Mounted transmitters in the housing is usually IP65

# Fuse

The conventional 15 or 20 A fuse or breaker in the supply wiring to an instrument is designed to protect the wiring, not the instrument

Component failures or circuit faults within the instrument may result in total destruction of the instrument. To minimise the damage and possible fire, a much smaller fuse, usually 0.25-4 A, is used in the instrument

# Grounding

A low resistance, non-current carrying metallic connection to the ground. This is important to protect from leakage current

The grounding can be of different types

- Bare or insulated wire
- Conduit enclosing the wires
- Structural steel of a building, not a good approach
- They also used to use water pipes, back when they were made of metal

# Reliability Engineering

Reliability is defined as the probability than an automation device will perform its intended function over a specified time period under conditions that are well understood

Two terms come up, 

- Dependability: Probability that the command is followed through 
- Security: Probability that the command is triggered

Reliabilty = average of dependability and security

