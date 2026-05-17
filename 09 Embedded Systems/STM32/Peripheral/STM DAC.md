This is about how [[Embedded System]] interfaces [[DAC]]

There are two on chip DACs, having output PA4, PA5

# Registers

## DAC_CR

This is the control register. Here, one can do the following:

- enable the DACs
- BOFFx (Buffer OFF for channel x)
	- This switches the output buffer, going from a low output [[AC|Impedance]] when 0 to high output impedance when 1
- TENx (Trigger enable)
	- This controls if the DAC is triggered by an external or internal event
	- If it's 0, then the DAC converts when data is written to DAC_DHR register
- TSELx (Trigger selection bits)
	- This is only valid when TEN = 1
	- If TSEL = 111, then the trigger is software
	- Others connect to [[Timer]]

## DAC_DHR

This is the DAC channel holding register

## DAC_DOR

This is the DAC's output register

Data stored in the DHR is automatically transferred to the DOR

It cannot be written directly and any data transfer to the DAC must be performed by loading the DHR

