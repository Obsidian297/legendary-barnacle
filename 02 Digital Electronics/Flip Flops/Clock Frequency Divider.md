This is a [[Digital Circuit]] used to reduce the frequency of the clock signal.

# How to Implement f/n divider

- Make a Mod n [[Counter]]
- Posedge [[Flip Flops]] alter output by 1 clock cycle
- Negedge flip flops alter output by 1/2 clock cycle
- Use an OR [[Logic Gates]] to combine the outputs for the final signal