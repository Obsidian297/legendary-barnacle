Here, we will be discussing how to design chips for implementing [[DC-DC Converter]] and other [[Power]] management related circuits

Typically, PMIC systems operated at higher frequencies with lower power, and [[Power Electronics]] operate at lower frequencies

However, recently, there have been changes in the operating range of both circuits.

The major difference is that power electronics are implemented using discrete components, while PMIC is implemented using integrated circuits

# Why to not use Voltage Divider

There are a couple of issues with using a simple resistor bridge:

1. Static power loss, current will always be flowing 
2. [[Noise in Analog Design]] will cause issues
3. The efficiency is limited in these designs, 90%+ is expected in most [[DC-DC Converter]] that work at 100mW
4. Loading can cause changes in the voltage



