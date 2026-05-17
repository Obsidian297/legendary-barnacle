This is a common module in [[Embedded System]]

It is a low [[Power]] clock, which uses [[Piezoelectric Effect]] to measure the time. 

It uses a coin battery.

#Sources 
https://www.youtube.com/watch?v=cCBu2VN0fu0

https://embeddedhash.in/real-time-clock-in-embedded-systems/

Now, every micro-controller comes in-built with a clock. What purpose does an RTC even have?

RTC stays on even if [[Power]] is turned off/disconnected. In fact, an RTC can last for years.

This allows the system to have an accurate track of the time, which is key for datalogging.

# How it works

	An RTC contains a quartz crystal oscillator, which vibrates at 32.768 kHz, which is $2^{15}$, which allows us to use a frequency divider to generate a 1 Hz square pulse.![[Pasted image 20250714143657.png]]

It uses [[Counter]] to store the time info, which it can feed using I2C

# Temperature Compensation

Due to [[Temperature]], RTC can experience [[Instrumentation#Drift|Drift]], which can cause errors.

To fix this, a temperature compensator should be used.

If du to temperature variations, the frequency increases, then, the control [[Register]] can re-count the same number.

If the frequency decreases, then the registers can skip some numbers

