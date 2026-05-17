We can treat [[MOSFET]] as a voltage controlled current source.

$$i_{x}=g_{m}U_{x}+\frac{U_{x}}{r_{o}}$$

![[Pasted image 20250814171857.png]]

If body-source aren't shorted, we can we now add another VCCS: $g_{mb}U_{bs}$ in parallel to the other VCCS

## Transconductance

 $$g_{m}= \dfrac{\partial I_D}{\partial V_{GS}} \Big|_{V_{DS}}$$  
    It tells us how much the drain current changes when the gate-to-source voltage changes at const $V_{DS}$
    
- **Small-signal effect:**  
    Appears as a **voltage-controlled current source**:

---

## Output Conductance
$$g_{ds} = \dfrac{\partial I_D}{\partial V_{DS}} \Big|_{V_{GS}}$$  

This is used to capture the Early Voltage, ie, the current going up in saturation mode.

$$r_{0}=\frac{1}{\lambda I_{DS}}$$

As the Early Voltage value is large, we can approximate its value to be $$V_{A}=\frac{1}{\lambda} $$

# Small Signal Ground

This is one of the concepts we use to create the small signal model.

Here, we take any constant voltage, like say [[Power]] or bias voltage to be [[AC]] ground

Now, if we use the [[MOSFET Amplifier]] circuit, a parallel $R_{D}$ is added between S, D

# Perturbations

All changes in the input voltages are covered in the output current

$$I_{D} = g_{ds}V_{ds} + g_{bs}V_{bs} + g_{m}V_{gs}$$

- DC inputs will contribute nothing, we are dealing with the small signal analysis, hence, there are no changes in voltage
- The $g_{bs}$ term refers to the source-body connection. 


# [[Modelling MOS' Capacitances]]

![[Pasted image 20250922193613.png|1200]]

 

