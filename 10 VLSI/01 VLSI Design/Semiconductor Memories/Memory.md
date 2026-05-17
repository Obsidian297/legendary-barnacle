The design constraints for a designing memory are a lot more tighter than that of other components.

Here are relevant terms:

- Effective area = $\frac{\text{Total Bitcell Area}}{\text{Total Chip Area}}$
	- Chip area takes into account the [[Decoder]]s, sense [[Amplifier]] etc

[[Flip Flops]] are not efficient for storage elements, they consume too much area

Modern memories use burst mode, where a start address is supplied and then data is read or written from sequential addresses in a burst.

This is useful when we are using large bit processor or when we are loading an image.

Some memories can retain their info even when [[Power]] is removed. Such are called non-volatile

# Organisation

We use row/column [[Decoder]] to access a particular memory

# Memory Timing Parameters

- Read Access Time
	- The delay between presentation of an address to a memory and the availability of data
- Row and Column Address Strobe
- RAS/CAS
	- The read access time is broken into two halves, RAS to CAS delay is he time gap required between the row and column address
	- A strobe is a pulse sent to confirm that that is the row/column we want to access
- Write recovery time
	- This is the interval needed between a write and pre-charge operation

# Read/Write Memories

These memories provide comparable times for read and write





