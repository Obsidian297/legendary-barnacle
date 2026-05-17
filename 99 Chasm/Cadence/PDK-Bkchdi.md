In [[CMOS Analog IC Design]], we are using [[Cadence]] with the tsc_018, informally named 180nm

# Minimum Length

While it is called 180nm, this is not the minimum length the [[MOSFET]] can hit, it's actually $165nm$

This is because of [[Small Dimension Effects]]

# Weird [[Capacitance]]

When looking at the capacitances at DC operating points, we see that $C_{gd}\neq C_{dg}$

This is because $$C_{12} = \frac{\Delta Q_{21}}{\Delta V_{12}}$$

This is because the mechanism of putting the charge is different.

Why is [[AC]] and DC $C_{21}, C_{12}$ so different?
#elab This is answered [[Capacitance#Why is Cgs different from Csg?|here]]


Perhaps there is some frequency dependence



