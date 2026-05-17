# Rectifiers

![[Pasted image 20240327144634.png]]

## DC voltage output

$V_{DC} = \frac{2}{\pi}(V_{peak} - V_{Diode \space Drop})$ 

## Ripple

Ripples are characterised as the small changed from the baseline value.

To avoid ripples, use a capacitor

![[WhatsApp Image 2024-03-29 at 14.01.10_6102ab55.jpg]]

Ripple factor = $\sqrt{\frac{V_{peak}}{V_{DC}}-1}$

## Rectifier Efficiency

$Efficiency = \frac{P_{DC}}{P_{AC}} * 100 \%$ 

# Regulator

![[Pasted image 20240328000512.png]]

Using [[Diode]], we can simulate [[Logic Gates]]

![[Pasted image 20240401102828.png]]

# Clipper Circuit

This is a circuit that stops the value of the signal from reaching above a given point. 

![[Pasted image 20240329003208.png]]

In reality, $V_{min}$'s amplitude will be reduced by 1 Diode Drop

Here we have a dual clipper

![[Pasted image 20240329005144.png]]

Take care with where the voltage is being measured from, if it is across the diode, then the diode drop will be shown on the graph

#Sources https://www.electronics-tutorials.ws/diode/diode-clipping-circuits.html

# Clamper

![[Pasted image 20260222033520.png]]

