This is about [[Gate Driver]] for [[Photodiode]] 

These are most commonly seen in phones.

The structure of the LED screen is 

1) Backlight
	1) In LCDs, the backlight is always ON
2) Polariser
	1) This controls the brightness of the screen
	2) If it's in [[Phase]] with the backlight, it will allow the light to pass
	3) There could be 3 different polarisers for each of RGB
3) Colour Filter
4) Polariser

#elab This is how LCD's liquid crystal name comes up. When voltage is applied, the liquid crystal changes its optical properties. 

OLEDs are able to provide perfect black pixel

# Backlight

This is a parallel bunch of series LED corresponding to each pixel.

Essentially when we measure their brightness, we see that there's a region where the brightness is proportional to the current through the LED.

Now each diode needs the knee voltage $V_{N}$. For a series of $k$ LEDs, we will need $KV_{N}$. For example, $V_{N}$ could be $1V$, we could have a string of 8 LEDs, which means that we need $8V$

The phone's battery gives 3.3V, so that means that we ned a [[DC-DC Converter|Boost Converter]] to provide the necessary voltage.

As mentioned before, we need to be able to control the current of the LEDs. 

We have a few options
- Analog Dimming
	- We can use a [[Current Mirror]] with a variable current source which sinks the current. When we change the brightness setting, we are actually changing the current through the path
		- Say the knee voltage changes, we would be radically increasing the [[Power]] consumption
		- To fix this, we can use [[Feedback]] control, similar to [[Buck Converter IC]] to ensure peak efficiency
	- We can use a [[Feedback#Buffer|Buffer]], allowing us to pass a reference voltage through a resistor. When we change the brightness setting, we are changing the reference voltage.
- PWM Dimming
	- We can use [[Pulse Width Modulation]] on a [[Switch]] that is connecting the LEDs and a fixed [[Current Source]]. With a high enough frequency, the human eye would not be able to perceive the LEDs' flickering
- Physical Dimming
	- We could have a knob that can physically change the capacitance of a [[Analog Filter]]. The filter is fed PWM control, which is then fed to a unity gain buffer

An issue with analog dimming is that as the current through the LEDs change, the wavelength of the LED changes, causing colour shift.

![[WhatsApp Image 2026-04-01 at 18.09.57.jpeg]]

This is an OLED driver

That control [[Switch]] essentially acts like a [[Sample and Hold Circuit]] 

The IREF is driven by a [[DAC]], which controls the current's valu from 0 to 50mA, in a resolution of 255 steps.

