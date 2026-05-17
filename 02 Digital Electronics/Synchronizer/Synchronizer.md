This relates to [[STA]]
# Metastability

Given a system, if the input value changes during the aperture time (ie, the setup and hold time), it takes some time to resolve itself into a known value. This time delay is called resolution time.

It arises due to 

- Bad design
- Asynchronous Inputs
- More clock Skew
- Interfacing different clock domains

The system needs to resolve itself before the next setup time, otherwise the system will fail.

# Toggle Synchronizer

Here, we are trying to [[Matching Different Frequencies]]

In cases where the input signal isn't transferred properly, like if the pulse gets covered, we can use a toggle synchroniser

![[Pasted image 20250619000222.png]]

![[Pasted image 20250619000309.png]]

# [[Handshake]] Based Pulsed Synchroniser

To stop back to back pulses, we can use a handshake using [[Feedback]]

![[Pasted image 20250619000858.png]]

# [[MUX]] Synchroniser

![[Pasted image 20250619001651.png]]

Say we have n [[Bits]] data

Using n 2-flop synchronisers is far too much. So, we can use MUX-based synchroniser to handle lar

# Synchronising Rules

During [[Data Signal Handling]], we must follow the following rules

- Always make sure that the signal to be synchronised is coming from a [[Flip Flops]], else, errors will come due to [[Logic Gates]] delay
- Always make sure that data is synchronised at once place only. Don't use multiple 2 flop synchronisers for multi-bit data
- Use special flops which can help avoid metastability

