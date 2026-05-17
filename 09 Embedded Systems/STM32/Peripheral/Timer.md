# Basics

If the clock to the timer comes from an internal source, such as a [[Phase Locked Loop]], it is called a Timer

Else, it is called a [[Counter]]

These can be used for a bunch of applications, such as 
1) Counting events
2) Making delays
3) Measuring time between two events

In STM32F4XXX board, we see the following
- 2 advanced control timers
- 8 general purpose timers
- 2 basic timers
- 2 watchdog timers

# System Tick Timer

![[Pasted image 20260427232445.png]]

It is used to monitor and control the system operations

SysTick is a 24 bit down counter which uses [[ARM ISA#Enabling Peripherals|AHB]]. It counts from an initial valu down to 0

STRVR should contain the valu N-1 for the count since it'll take one extra cycle to reach 

The highest valu that can be loaded into this register is `0x00FF FFFF`.

## SysTick [[Register]]



![[Pasted image 20260427233413.png]]

1) ENABLE
	1) The ENABLE bit of STCSR enables or disables the counter
	2) When it is set, the counter initialises the STCVR with the value of the SysTick Reload Value Register
	3) After initialisation, the counter counts down until it reaches 0
2) COUNTFLAG
	1) When it underflows, it sets the COUNTFLAG bit to HIGH, indicating an underflow
	2) Upon underflow, the counter reloads the value of STCVR and restarts counting
	3) The flag remains high until it is cleared by software or when the counter is read again
3) TICKINT
	1) If this is 1, an [[Interrupt]] occurs when the COUNTFLAG is set
4) CLKSOURCE
	1) If this is 0, then the clock comes from an external source
	2) When this is cleared, the SysTick will run at 1/8th frequency of the processor clock
5) UIF
	1) UIF bit is present in the TIMxSR register. This is an overflow flag.
	2) When the timer counts down from a starting value and reaches 0, UIF is set HIGH
	3) The difference between this and COUNTFLAG is that UIF needs to be manually cleared


# Pre-scaler

SYCLK goes through AHB and APB prescaler before it is fed to peripheral modules

AHB can divide the clock by up to 512, while APB can divide up to 16.

There is another pre-scaler: TIMx_PSC. This can divide by 1 to 0xFFFF

# Watchdog Timer

This is a countdown timer that forces a system reset if the code stops working.

The code will refresh the watchdog. If it fails to reset the watchdog, then the timer will reset the system

# CCRx

This is called the Compare/Capture register

![[Pasted image 20260428015921.png]]

