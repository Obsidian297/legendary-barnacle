#practical 

This is the hardware implementation of our [[Verilog]] code, ie, the [[Digital Circuit]]

#elab 
The difference between an FPGA and [[Arduino]] is that the FPGA actually creates the hardware to create the processor, while Arduino simply uses the processor

# Process to make FPGA
# Timing
![[WhatsApp Image 2025-02-18 at 21.35.39_57787809 1.jpg]]
# Power

Here is an example of a power report
![[WhatsApp Image 2025-02-18 at 21.35.21_c20c3743.jpg]]

Here is a breakdown of all of the terms

- Device Static Power: It is the [[Transistor]] leakage power. It is measured by programming a blank bitstream into the device. It represents the steady state intrinsic leakage of the device
- Design Power: It is the dynamic power (ie, instantaneous)of the circuit. This power depends on the voltage levels, logic and routing resources. It also includes the static current from I/O terminals. Key point is that it doesn't include the power supplied to off-chip devices
- Total on-chip power is the sum of the static and design power
- Off Chip Power: It is the current that flows from the supply source


# Utilisation
![[WhatsApp Image 2025-02-18 at 21.36.06_5d7788f3.jpg]]


