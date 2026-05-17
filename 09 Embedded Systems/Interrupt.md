# Use Cases
- Real-time processing: Interrupts allow the microprocessor to respond quickly to external events in real-time, such as user input or hardware signals. This is particularly useful in applications such as control systems and data acquisition systems where time-critical operations are required.
- Multi-tasking: Interrupts enable the microprocessor to perform multiple tasks simultaneously by temporarily suspending the current task and executing the ISR for the interrupting event. This allows the microprocessor to switch between different tasks and maximize the utilization of system resources.
- Input/output operations: Interrupts can be used for handling input/output operations, such as data transfer between the microprocessor and external devices. This allows the microprocessor to perform other tasks while waiting for input/output operations to complete.
- Error handling: Interrupts can be used for error handling and exception handling, such as detecting and recovering from hardware or software errors.
- Power management: Interrupts can be used for power management, such as putting the microprocessor into a low-power mode when it is not needed and waking it up when an interrupt occurs
# Issues to consider when handling Interrupts

- ****Priority conflicts:****  If multiple interrupts with different priority levels occur simultaneously, it can lead to priority conflicts and result in incorrect operation or system failure. Therefore, the priority levels of each interrupt signal need to be carefully designed and tested to avoid conflicts.
- ****Race conditions:**** Race conditions can occur when multiple processes try to access the same resources, such as registers or memory locations, simultaneously. This can lead to incorrect results or system failure. Therefore, interrupt handlers need to be carefully designed to avoid race conditions, such as by disabling interrupts during critical operations.
- ****Interrupt latency:**** Interrupt latency is the time delay between when an interrupt occurs and when the corresponding ISR starts executing. Interrupt latency can affect the system's responsiveness and real-time performance. Therefore, interrupt handlers need to be designed to minimize interrupt latency, such as by using fast interrupt service routines and optimizing the interrupt handling process.
- ****Interrupt nesting:**** Interrupt nesting occurs when an interrupt occurs while the microprocessor is executing an ISR for another interrupt. Interrupt nesting can lead to complex interrupt handling and priority conflicts. Therefore, interrupt handlers need to be carefully designed to avoid interrupt nesting, such as by disabling lower-priority interrupts during critical operations.
- ****Interrupt overhead:**** Interrupt overhead is the additional processing time and resources required to handle interrupts. Interrupt overhead can affect the system's performance and efficiency, especially if the system experiences a high volume of interrupts. Therefore, interrupt handlers need to be designed to minimize interrupt overhead, such as by optimizing the interrupt handling process and reducing unnecessary operations.


# What is an Interrupt?

This is a software program that begins its execution due to some asynchronous event, like a button push. The software that handles them is called the Interrupt Service Routine

#caveat In Cortex-M, the interrupts are handled by NVIC (Nested Vector Interrupt Control), which can support 240 IRQs (Interrupt Requests), a Non-Maskable Interrupt (NMI), a SysTick (System Tick) timer interrupt, and a number of system exceptions.

## Interrupt Handling
![[Pasted image 20260210113705.png]]

Essentially, the processor accepts an exception if the following conditions are met:
- The processor is running (not in halted or rest state)
- The exception is enabled
- The exception has higher priority than the current priority level and isn't blocked PRIMASK

Now, the registers are stacked and the starting address of the exception 

The PC is updated with the starting address of the exception register, and the LR is updated with EXC_RETURN -> first 27 bits are set to 1
![[Pasted image 20260223185250.png]]

- EXC_RETURN(4) is 0 when FPU is available
- EXC_RETURN(3) is 0 to return to HANDLER
- EXC_RETURN(2) is 0 to return to MAIN stack
- EXC_RETURN(1) and (0) are reserved

Nested interrupts use MSP
# Types of Interrupts

![[Pasted image 20260209215425.png]]

# Primask

Primask is a special [[register]] that tells us if we should consider interrupts or not. This is called masking the interrupts

Setting PRIMASK to 1 prevents all exceptions with configurable priority from activating, including SysTick, PendSV, and external interrupts. 

However, exceptions like Hard Fault, NMI, and Reset will still trigger even with PRIMASK = 1.


