There are two types of communication protocols:
1. Synchronous
	1. This requires an extra wire for clock
2. Asynchronous 
	1. This uses parity bits to signal the start and stop of the message

# Serial Data Transfer

## Advantages

- Serial data transfer reduces the number of wires needed, which is quite great for long distance communication
- At high speeds, it's difficult to match delay for parallel bits

## Execution
![[Pasted image 20260428054952.png]]

Words will be parallelly loaded, but serially sent. Then, a [[Register]] will be used to recreate the word on the receiver's side

One way to ensure synchronisation between the transmitter and receiver is to use the same clock. However, sending the clock only makes sense for small distances.

In general, we add a **frame** of data, which makes sure that the two ends become synchronised. 

A standard frame is to use 0 as the start bit, and 1 as stop bit. This ensures that each frame begins with a negative edge.

Each new bit is placed on the serial line after a time T, which is called bit time. In frequency terms, this will be called the **Baud Rate**

We will ensure that the first sampling instant is offset from the writing instant by half a bit time. This ensures that the middle of the bit is sampled, when the bit is stable.

### Parity Bit

The transmitter and receiver agree to use either even or odd parity.

The receiver ensures that the count matches the agreed upon standard. If not, it can signal an error and request for appropriate action, such as re-transmission.




# Types Of Communication Protocol

- [[I2C]]
- [[SPI]]
- [[UART]]
- [[LoRa]]
- [[RS232C]]
