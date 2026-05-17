#elab #caveat #onpaper #application 
Here, I am using everything I learnt in [[Control System]] and trying to get intuitive sense out of it using MATLAB. I am taking a transfer function, and then taking its [[Root Locus]], [[Nyquist Plot]], [[Bode Plot]] and [[Frequency Response]]

# Code

This is the code I used
```matlab
clc; clear; close all;

% MATLAB script for analyzing a transfer function

% Get user input for numerator and denominator coefficients
num = [1];
den = [1 0];

% Create the transfer function
sys = tf(num, den);

% Plot Root Locus
figure;
rlocus(sys);
title('Root Locus');
grid on;

% Plot Bode Plot
figure;
bode(sys);
title('Bode Plot');
grid on;

% Plot Unit Step Response
figure;
step(sys);
title('Unit Step Response');
grid on;

% Plot Nyquist Plot
figure;
nyquist(sys);
title('Nyquist Plot');
grid on;

```


# Attempt 1
I am taking $\frac{s}{{s^{2}+4s + 9}}$ and $\frac{1}{{s^{2}+4s+9}}$ 

![[Pasted image 20250405040203.png]]

As you can see, adding the derivative term caused massive spike in in the unit step response of the function

