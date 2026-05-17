There are many variations of USB

# Type A

USB Type A has 4 wires:
- VBAT
- GND
- D+
- D-

VBAT, GND are used for [[Power]]

D+, D- are used to send data over.

Now, the USB needs to understand if the connection is used for [[Battery Charger]] purposes or data transfer situation.

1) Standard Downstream Port (SDP)
	1) Here, D- will be set at 0
2) Dedicated Charging Port (DCP)
	1) Here, the sender will set 0.5V at D+, and a 50uA [[Current Source]] at D-. There is a [[Resistor Network]] connecting D+, D- through a 200$\ohm$ resistor t the host side
	2) The voltage is sensed, if there is not much change in voltage at D-, it is DCP mode
3) Charging Downstream Port (CDP)