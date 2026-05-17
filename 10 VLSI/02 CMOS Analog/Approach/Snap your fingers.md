- When handling [[Analog Design]], we have many inter-related factors
	- Choose the parameter that affects the most number of other factors
	- Try to approach factors that allow you to figure out other parameters without needing to guess the other parameters, like using GBW when we have the current to find the gain without needing to substitute some value for the W/L ratio
- The gain that we calculate on pen/paper, that is the 3dB gain
- Fix the Length first
	- This is so that CLM Factor is fixed
	- Remember to minimise the area requirements, ie, the product of $W \times L$
- The other parameters are more important than the gain, first make sure the [[Stability]] requirements are met
- Too much [[Bode Plot#Phase Margin|Phase Margin]] can cause the system to have a slow [[Response]]
	- Each individual sin wave (think about [[Fourier Transform]]) will have more phase, meaning that the response will take a lot of time to come
	- Also, phase margin isn't the only important factor in the response, we need to know where the $\omega_{ugb}$ is located, if that is at a low valu, then we will still see ringing
		- This makes sense because the higher frequency components will be coming after the $\omega_{ugb}$, causing the oscillations
- While modifying a given topology, we only have $\frac{W}{L}$ and $V_{ov}$ to change the parameters
- We would like to have a -20dB slope when the plot is crossing $\omega_{gb}$
- Usually, the input transistors are kept at minimum length

## Common Values

- $V_{ov} = 0.15 \rightarrow 0.2V$
- [[Bode Plot#Phase Margin|Phase Margin]] is 60 degrees, this leads to very less overshoot
	-  $C_{C} \geq 0.22C_{L}$ 
- Determine a slew rate which is 10 times faster than the settling time specification, assuming that the output slews approximately half of the supply rail
- Typically, we keep the zero to be 10 times the GBW

# Important Formulae
## General

$$g_{m} = \frac{2I_{D}}{V_{ov}}$$
## 2 Stage [[OpAmp]]

$$GBW = \frac{gm_{1}}{C_{C}}$$

$$Z = \frac{gm_{2}}{C_{c}}$$

Keep the zero at least 10 times the GBW

$$P_{1}= \frac{1}{gm_{2}R_{2}R_{1}C_{C}}$$
$$P_{2} = \frac{gm_{2}}{C_{L}}$$
$$SR = \frac{I_{tail}}{C_{C}}$$

