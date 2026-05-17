This is a tool used to calculate the [[Deriving Circuit Equations#Impedance Transformation|Transformed Impedance]]

Let us define the normalised impedance: $$z = \frac{Z_{L}}{Z_{C}}$$

$$z = \frac{1+\Gamma}{1-\Gamma}$$

We must work in [[Polar Coordinates]]

# Reading the Chart

There are 4 circles that are used for scale, while the 5th circle is where we mark the values

There are scales at the bottom for purpose of calibration

- The CW circle shows distance from generator
- ACW circle shows distance from load
- Traversing the circle once means traversing $\lambda/2$


## Using the chart

- First, locate the initial condition
	- You will be given the transmission coefficient in [[Polar Coordinates]]
	- Make a circle from the origin with radius being the magnitude
- Now, locate the wavelengths the point is away from the generator
- Now, if we want to find the reflection coefficient at a particular distance (which will always be expressed in terms of $\lambda$), traverse the circle that particular distance to find the angle

Some additional points:

- The voltage minima is located at the short circuit point (leftmost point)
- The voltage maxima is located at the open circuit point


# The Circles
## Reactance
$x=\pm 1\rightarrow C:(1,\pm 1)\rightarrow r=1$

$x=\pm 2\rightarrow C:(1,\pm 0.5)\rightarrow r=0.5$

$x=\pm \infty\rightarrow C:(1,0)\rightarrow r=0$

$x=0\rightarrow C:(1,\infty)\rightarrow r=\infty$

These circles represent loads that have normalised reactance equal to the radius

## Resistance Circle

$$C:\left( \left( \frac{r}{r+1} \right),0 \right), \text{radius} = \frac{1}{r+1}$$

On the real axis, the normalised resistance component is given

Now, for any load, once we locate the intersection of the two circles, we can find the $\gamma$

# Admittance Calculations

This is useful when the loads to the [[Power Lines]] are in parallel

Now the smith chart is mirrored

Remember that the reactance will be flipped

## Flipping the Smith Chart

We can flip the chart, however, there is one issue:

The short circuit becomes the leftmost point. This is because we are still dealing in $\Gamma$ 

