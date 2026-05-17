MQTT, or Message Queuing Telemetry Transport, is a broker, ie, an [[Communication Hierarchy#Application Layer|Application Layer Protocol]].

MQTT and ALPs in general decide the following:
- Message format
- Request structure
- Commands
- Status code

This has low [[Power]] consumption, simple implementation and reliable even in poor bandwidth

There are 3 levels of Quality of Service:
0. At most once, fire and forget
1. At least once, acknowledge the delivery
2. Exactly once, it prevents duplicate messages

The message is created as follows:
1. Fixed header
2. Control Byte
3. Message


![[Pasted image 20260204221626.png]]

# Broker [[Memory]]

There are 3 cases:

1. Normal Publish
	1. Message published and subscriber is online, the broker forwards the data to the subscriber
	2. Message is published and subscriber is offline, message is lost forever
2. Publish with Retain Flag
	1. To avoid this, a retain flag is set. The broker will store the latest value locally.
	2. The publisher can keep updating values
3. Broker with Persistent Session


# Last Will

This is the final message an [[Embedded System]] sends before it disconnects