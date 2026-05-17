Here, we are designing a [[Differential Amplifier]], the OTA

$$A_{DM} = \frac{gm_{1}}{g_{o_{6}}+g_{o_{2}}} = \frac{v_{o}}{v_{{id}}}$$

The circuit will have 2 poles, 
- one at the output node $\omega_{p} = \frac{g_{06}+g_{02}}{C_{L}}$
- One at the mirror node $\omega=\frac{gm_{5}}{C_{M}}$


$$GBW = \frac{g_{m}}{C_{L}}$$

- Using ICMR values, we can find out the [[MOSFET]] W/L ratios
- Run DC Analysis to find out what region each of the MOS are in
	- If all the MOS aren't in SAT, see which MOS has the largest drop, and decrease that