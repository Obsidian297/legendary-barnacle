This is a very common tech seen all throughout [[Electrical Engineering]]

There are 3 types of PWM:
- Single PWM
- Multiple PWM
- Sinusoidal PWM

We will define two terms:

- $m_{a} = \frac{\text{peak amplitude of the control voltage}}{\text{amplitude of carrier}}$
- $m_{f} = \frac{\text{PWM frequency}}{\text{fundamental frequency}}$
	- We want $m_{f}$ to be an odd integer because
		- If it is not an integer, the output will contain sub-harmonics
		- If it is even, it might contain DC harmonics 
		- For three phase systems, we'd want $m_{f}$ to be an odd multiple of 3
# Single PWM

Here, we only see one pulse every half cycle

The gating [[Signals]] are made by comparing a rectangular reference signal to a triangular signal. The frequency of the reference signal determines the fundamental frequency of the output.

We will define a term called the amplitude modulation, which is the reference of the reference voltage to the carrier's peak (triangular wave)

$$V_{o, rms} = V_{d}\sqrt{ \frac{\delta}{\pi} }$$

- Where $\delta$ is the phase when the carrier pulse is less than the reference rectangular pulse

# Multiple PWM

Here, the carrier signal has a much higher frequency, which means that in a half cycle, there are multiple pulses

Number of pulses is $P=\frac{f_{carrier}}{2f_{ref}}$

$V_{o,rms} = V_{d}\sqrt{ P \frac{\delta}{\pi} }$

Here, the distortion factor reduces considerably.

$DF_{n}=\frac{Vo_{n}}{Vo_{1}}\frac{1}{n^2}$

# Sinusoidal PWM


Instead of keeping the same pulse width, here, we will vary the width of each pulse based on the amplitude of the sine wave

Here, DF, THD are considerably reduced
![[Pasted image 20251120040436.png]]
We will generate the PWM by comparing a sin wave and a triangular carrier wave.

We will use a [[Analog Filter|LC Filter]] to remove the very high frequency components at both the input and output side

