#elab #caveat #onpaper #application 
[[Nyquist Plot#Bode Plot|Bode Plot]] of [[OpAmp with Capacitors]] represent ideality, where the following are a non-factor:
- [[OpAmp]]'s max frequency response
- [[Signals]] Generator's max output frequency
- [[Power]] source given to OpAmp

By playing around with circuits, I was able to better fine-tune my understanding of how to troubleshoot a circuit

For example, while a [[Nyquist Plot#Bode Plot|Bode Plot]]may suggest that the cutoff frequency of an [[OpAmp with Capacitors#Differentiator|Differentiator]] is $x$ Hz, it may happen sooner because the opamp's max frequency response isn't as high as the differentiator, or, more to basics than that, the signal generator isn't able to output that high of a frequency.

Furthermore, it's important to understand how cutoff works

It doesn't behave like a step function, it's a lot more lenient, there's a drop-off, similar to the $3dB$ frequency