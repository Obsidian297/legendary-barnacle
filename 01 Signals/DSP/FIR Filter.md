#Sources https://www.youtube.com/watch?v=4e_ffrF6HT4

This is a type of [[Filter]] that uses the Hamming Window

As seen in [[Aliasing#Zero Order Hold|holding]], the best function to hold is the sinc function, as its [[Fourier Transform]] gives us a rect, which allows us to precisely define which frequencies to keep, and which to neglect.

However, there is a big issue: the sinc function goes till infinity 

This filter has all of its [[Singularity|poles]] at origin.

#elab This makes sense because an IIR filter has feedback, which means that the poles are not at origin (refer to [[Z Transform]] properties)

