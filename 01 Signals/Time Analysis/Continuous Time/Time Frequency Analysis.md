This is useful for analysing [[Signals]] whose frequency content changes with time

Take 2 signals, first one is 50Hz for time $t$ and 100Hz for the same time

and then the other one is 100Hz for $t$ and 50Hz after that

If we do the [[Fourier Transform]], we will see the same peaks at 50, 100Hz

However, both signals are clearly different

To account for this temporally variant signal, we can use [[Digital Filter#Windows|Windows]]

Be careful about the window, if we multiply by a rectangular window, in frequency domain, we will see [[Convolution]] with a sinc, causing a lot of distortion

