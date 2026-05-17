This is a [[Electronic Device]] which has 4 layers, therefore, 3 [[Junction]]s.

These are also called Silicon Controlled Rectifier

There are 3 terminals: 
- Cathode
- Anode
- Gate

The sequence is:
- If the voltage keeps increasing, nothing happens. After a point, breakdown will occur, which is called Forward Breakdown Voltage.
- The gate current starts increasing the flow of current through the thyristor as it breaks down the 
- This starts the operation in the negative resistance zone
- The latching current is reached, which is when the thyristor starts conducting without need of gate current, changing mode from BLOCKING to CONDUCTING
- Once the voltage drops below the necessary amount, the current drop till Holding Current

These devices are used for loads which has [[Motional EMF]]

- Say the back emf is E, and we have a sinusoidal input
- The sinusoidal input is equal to E at $\theta_{1}, \theta_{2}$
- This tells us that we can only send the trigger pulse between $\theta_{1}, \theta_{2}$, since that is when the thyristor is forward biased

# Thyristor [[Rectifier]]

Uptil [[Phase]] = 90, the [[Power]] will flow normally, but once it goes over 90,the power will flip. At 90, the power flow balances.

The important point is that the voltage can flip, but the current cannot

Look at a [[DC Motor]] running at full speed. We want to shut it down.
1. We shut down the supply voltage
2. Then, we disconnect it
3. Reverse the back emf so that the power flow is reversed. Make sure that the back emf is higher than the rectifier emf, which makes the current act as the braking current

## Effect of Source [[Induction]]

As inductor doesn't allow change in current, when the rectification takes place, there will be delay, given by $u$ rads

Basically, we will not be getting a square wave, it's more of a trapezoidal, which has transition time $u$

$u$ depends only on the loading conditions

$V_{d}$ decreases due to the source inductance
$$V_{d} = 0.9V_{s}cos\alpha - \frac{2\omega L_{s}I_{d}}{\pi}$$

The power factor goes up due to the source inductance. This is because the trapezoidal wave is more similar in shape to the sinusoidal than the square wave.

$$\text{Power Factor} = \frac{{I_{s}}_{1}}{I_{1}}D_{PF}$$

This might seem pretty counter-intuitive, but manufacturers actively increase the source inductance so that the input power factor improves

# Deciding the firing angle

$$\alpha = 180\degree - (\beta+\gamma)$$

Where
- $\alpha$ is the firing angle
- $u$ is the commutation angle
- $\gamma$ is the extinction angle ensuring the next cycle has enough time for voltage to establish and propagate

$\gamma=\omega t_{r}$

Where $t_{r}$ is the reverse recovery time for the electronic component.
# Misc Points

- 1 pulse means only one thyristor
- 2 pulse means 4 thyristors
- When taking the total [[Power]] delivered to the load, we need to take [[Basics of Electrical Engineering#RMS|RMS]] value
	- When looking at the DC component, then, we will take the AVG value
- 

