# What is a Signal?
It is a function that conveys information about a phenomenon.

Information is inversely proportional to the probability of the event occurring.
## Analog  Signal
Analog functions are continuous function of time.

## Digital Signal

Digital signals are functions that are discrete.

# Modulation

Modulation is the act of adding information onto a signal.

Amplitude, frequency or phase can be modulated

Phase Modulation is incredibly hard to detect.

# How to use a signal?

$$Measure \rightarrow Process \rightarrow Act$$

## Measure

We measure physical signals, which are [[Signals#Analog Signal|analog]] in nature.

We use sensors and transducers.

The key goal is to capture critical events occurring in the physical world.

## Processing

Here, we want to extract the information that we measured, rejecting noise.

## Digitization

Here, we take snapshots in time, sampling specific values in time and quantizing the processed signal. 

There is a loss of information, which is traded off with the quality of the digital signal

# Signal Energy

It can only be calculated either when

1) Signal tends to 0 as $T \rightarrow \infty$
2) Signal is periodic

$$E_{f}= \int_{-\infty}^{\infty} |f(t)|^2 dt$$

Which is the [[Basics of Electrical Engineering#Average Voltage|Average Voltage]] formula

#caveat 
This excludes $u(t)$ and other constant functions since they don't converge to 0

#elab 
The reason why we are using $|f(t)|$ instead of just $f(t)$ is because the signal may be [[Complex Number|complex]] 

Power is given by

$$P_{f} = lim_{T \rightarrow \infty} \space \frac{1}{T} \int_{-\frac{T}{2}}^{\frac{T}{2}}|f(t)|^{2}dt$$

It makes more sense to talk about the [[power]] of the signal when the **signal is everlasting**

Power signals have finite average power

The energy here doesn't refer to the total energy, rather the energy capability of the signal 


## NEP

NEP is a signal that is neither energy nor power signal. 

A simple example is a signal that shoots up to infinity, ex $tan(t)$

## Looking at the frequency domain

Here, we will use [[Fourier Analysis]] to find the signal energy in the frequency domain.

$E_f = \frac{1}{2\pi}\int_{-\infty}^{\infty}|F(\omega)|^{2} d\omega= \frac{1}{\pi}\int_{0}^{\infty}|F(\omega)|^2 d\omega$

$|F(\omega)|^2$ is referred to as te spectral energy density

## Essential Bandwidth

As the spectra of signals goes off to infinity, we need to set which signals are considered important.

We will say that frequencies beyond $B$ have negligible signal energy.

## Spectral Energy and [[Convolution#AutoCorrelation|AutoCorrelation]]


Autocorrelation is defined as $f(t)*f(-t)$

The [[Fourier Transform]] of the autocorrelation gives $|F(\omega)|^2$, ie, the power spectral density


# Causality

Causal signals are signals that begin when $t = 0$

Anti-causal end at $t=0$

# Signal Operations

For any signal, we can apply the following operations

1) Time Shifting
	1) Adding delay/advance
	2) Time reversal 
3) Amplitude Scaling

These operations can be combined, similar to a [[Linear Combo]]

To easily handle the combinations, 
use SHIF-SCAL: 

**Shift First, Scale Later**

#caveat 
For discrete scaling, if the sample is now at a non-integer, it will be discarded