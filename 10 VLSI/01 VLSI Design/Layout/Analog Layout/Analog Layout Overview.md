This deals with [[Layout]] of [[Analog Design]]s

# Upcoming Topics

- Floor Plan
- NWell Effect
- [[Pin]]
- Resistance Matching
- Trimming
- Capacitance Implementation
- Unit Cell
- [[EMC]]

# Misc

- Every 20-30 $\mu$m, there should be a well tap
# Unit Cell


# Resistance

Every layer has resistance, such as N Diffusion, P Diffusion, sheet metal, polysilicon resistor.

Every resistance actually comes in the form of a [[Power Lines|distributed]] [[RC Circuit|RC]] ladder

Each resistor choice needs to be justified very strongly, factors such as the [[Temperature]] coefficient
## Sheet Resistance

Each metal or [[Conductor]] that we use for a particular PDK has a certain value of resistivity.

Each unit cell has a particular valu of resistance. 

Using [[Doping]], we can control the resistance of the conductor.

Divide the sheet resistance path into squares, use that to figure out the resistance.

This sheet resistance is very important for [[Interconnect]], especially if an external load is being driven.

Say is there's a [[Capacitance]] located externally, and an [[OpAmp]] is driving it. The interconnect will end up forming a [[Control System|Pole Zero]] system, causing unpredicted behaviour.

## Resistance of Metal Layer

The lower metals have higher resistance. This is because the lower metals have lower thickness.




# How to do Analog Layout

## Guidelines

1. Identify Matched Devices
2. Device Splitting
3. Device Generation
4. S-D Reconfiguration
5. Source Routing
6. Drain Routing 
7. Gate Routing
8. Matching Consideration
	- Do note that the [[Parasitics]] of the [[Interconnect]] need to be matched
9. Dummy Device Addition
10. Dummy Device Addition
11. Guard Ring Addition
12. Layout Integration
13. DRC
14. LVS
15. PEX
	- PEX should be done just at the end, while LVS, DRC should be repeated
16. Post Layout
17. Design Review


