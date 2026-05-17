This is a very common circuit that is often seen in [[Communication Protocol]]

# Why to Pull

While sending data, we send it in the form of pulses. 

If we need the data to be high, we can just connect the data line to the VDD.

However, once we want the data to go low, and if we disconnect the VDD line, we end up with a floating voltage. This is not good cos it can cause error in the message or even physical damage.

To avoid this, we can PULL DOWN the line to [[Ground]] by connecting the line through a resistor.

By adding a resistor, we ensure that when the line is pulled to VDD, we don't need to worry about a short circuit happening.

