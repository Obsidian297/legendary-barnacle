Using an [[ADC]], which both samples and quantizes a given analog dataset, data can be converted to binary for ease of use, in the following form

$D_{n} D_{n-1} ... D_{2} D_{1}$

In general, the voltages corresponding to the analog and digital signals are related as

$Analog \space Output = K * Digital \space Input$

$K$ refers to step size

[[Gray Code]] is used to convert one bit to another 

# [[Instrumentation#Resolution|Resolution]]


It refers to the smallest change in the digital input that could cause a change in the analog output

Basically, it refers to the weight associated with each of the digits in the bit.

If a bit is referred to as $DCBA$ 
it will be converted as $D*2^{3} + C*2^{2} + B*2^{1} + C*2^{0}$

$$\% \space resolution = \frac{step \space size}{full \space scale} * 100 \% = \frac{1}{no \space of \space steps} * 100 \%$$ 

Number of bits can be calculated as

$$resolution = \frac{full \space scale}{2^{n}-1}$$

Where $n$ is the number of bits

The reason the steps are $2^{n}-1$ is because if there are $k$ consecutive voltage levels, there will be $k-1$ steps
# Quantization Noise

It refers to the [[Noise]] incurred by the signal when it undergoes ADC

# Units

![[Pasted image 20250423231405.png]]
