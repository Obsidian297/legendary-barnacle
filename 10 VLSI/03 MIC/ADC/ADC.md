There are 3 types of ADCs, depending on how many clock cycles are used for the conversion, similar to [[Big O]]

- Order of $2^{N}$ : [[Integrating Converter]]
- Order of $N$: [[Successive Approximation ADC]]
- Order of 1 clock cycle: [[Flash Converter]]

These three swing between speed, [[Power]] and accuracy

![[Pasted image 20260428020053.png]]
# Monotonicity

ADCs are required to be monotonic.

This is due to [[Feedback]], if there is no clarity if the bit value increased or not, the feedback can swing from negative to positive, which can mess up the circuit


# Important Parameters

## Offset Voltage

This is the output voltage the ADC gives when the input is 0

## Gain Error

Here, we take a look at the output voltage. We subtract the offset voltage and then take a look at the slope connecting the staircase [[Control System#Transfer Function|Transfer Function]]'s midpoints

To find the gain error, take the MSB output, subtract the offset voltage, and subtract that from the ideal MSB output

To adjust for the gain error, do $$\text{Actual Output} + \frac{\text{Gain Error in LSB}}{2^{n}-1}\times(\text{Bit of Interest})$$
## Differential Non-Linearity

This is the difference between the actual step size and the ideal step size.

## Integral Non Linearity

Here, take the difference between the adjusted values (removing gain error and offset error) and the actual values

