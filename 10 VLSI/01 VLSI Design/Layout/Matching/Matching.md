If two [[MOSFET]] are matched, this means that all their properties are the same. However, du to PVT variations, we see that MOS rarely ever share the same properties.

Matching is how these mismatches are handled in [[Analog Design]]

Matching in a layout is required to provide the same [[Parasitics]] variation to all devices in a matching group
# Mismatches

There are two types of mismatch

- Random Mismatch
	- This is what [[Monte Carlo]] measures
- Systematic Mismatch
	- This is something that is in ur control

## Sources of Mismatch

- Thermal Distribution
- Mechanical stress

# Body Matching

To save area in the [[Layout]], we can make a common body terminal, and then ground it for all nMOS.

This is also process dependent

# Interdigitation

ALWAYS SPLIT IN EVEN NUMBERS

This is matching preferred in situations where current is important, such as [[Current Mirror]] and [[Current Source]] 

Here, we reduce the error by mixing and matching transistors so that the average of a particular value

If we are going with 4 fingers, use the following order
- AABBAABB
- ABBAABBA
	- This is preferred due to better [[Parasitics]]




# Common Centroid Matching

This is matching preferred in situations where $VGS$ or $VTH$ are important.

It is highly recommended that [[Differential Amplifier]] is matched using this technique

Say we are matching 2 devices. We will make sure that the centroid of each device is the same.

This cancels out linear gradients since we are taking the linear average.


## Looking at [[Differential Amplifier]]

If the transistors aren't matched in a diffamp, we are trying to eliminate COMMON MODE [[Noise]]

If there is mismatch, this leads to improper removal of the common mode signal.


# Dummy Devices

We put extra devices that are located at the edges, which have each terminal shorted to [[Ground]]. These devices don't affect the performance.

These are put at the edge so that any imperfections due to etching aren't affecting the MOS that are actually in operation.