Here, we are talking about the [[Embedded System]] implementation of [[ADC]]

There are 3 on-chip ADC modules, which support up to 16 external analog input channels and 3 internal sources while [[MUX]]ing

# Parallel vs Serial

In serial ADC, it takes less area, but it will take more time since the MCU is only getting one bit at a time

[[SPI]] module is designed to clock in the data so that the CPU doesn't need to spend time directly on acquiring the data.

# ADC Implementation

Here, we see [[Successive Approximation ADC]]

## Register

![[Pasted image 20260428021443.png]]

### GPIO_MODER 

This controls the mode of the ADC. 

- 00 means RESET
- 01 means General Purpose
- 10 means alt function
- 11 means analog

### RCC_APB2ENR

As seen in [[ARM ISA]], we need to enable the appropriate register in RCC_APB2ENR

### ADC_SMPR

This is used to set the sampling time

![[Pasted image 20260428020932.png]]

### Control Register 1

- RES$[1:0]$
	- This tells us the resolution of the system
	- 00 is 12 bits, while 11 is 6 bits
	- This also changes the minimum hold time
- OVRIE 
	- This tells us if we want to generate an error if overrun occurs
- AWDEN
	- This is used to enable the analog watchdog
- EOCIE
	- This generates an interrupt when conversion is complete
- AWDCH
	- This selects which ADC channel the watchdog looks at

### Control Register 2

- SWSTART
	- This is used to set if we want the ADC to be hardware or software trigger (SWSTART = 1)
- ADON
	- This is used to turn on the ADC
- ALIGN
	- This is used to shift the output to be moved to the left if it 1
	- Basically, where should the empty 0 come, should they be on the left or on the right
	- Left makes signed value calculation easier
### Data Register

This holds the conversion result

![[Pasted image 20260428021149.png]]

### ADC_SR

This tells us the status of the ADC

- OVR
	- This tells us if data is lost. This occurs if we do not read the result of the last conversion from the data register
- EOC
	- This bit is set by the ADC itself at the end of each conversion of a channel.
	- It is cleared by software or by reading the data register