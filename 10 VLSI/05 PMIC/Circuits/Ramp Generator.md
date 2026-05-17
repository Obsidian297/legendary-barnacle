This circuit is used to generate ramp.

Here, we will use a [[MOSFET]] as a current source, which will feed a [[Capacitance]]. 

We will feed the capacitance' voltage to a [[Comparator]], which will compare with a reference voltage. 

Once the comparator is triggered, a MOS that is kept parallel to the cap will turn on, which will form an [[RC Circuit]], draining the cap. 

However, there are quite a few issues with this simple implementation
1. The capacitor will take finite time to discharge, which will cause non ideality to the shape
2. Once the comparator goes high, the MOS will only be ON briefly, causing only partial discharge
	1. To overcome this, we can add a [[Pulse Generator]] 

