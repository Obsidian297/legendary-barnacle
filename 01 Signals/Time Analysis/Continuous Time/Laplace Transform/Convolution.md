# Convolution

The concept of convolution is necessary as $\mathcal{L}[FG] \neq \mathcal{L}[F] \mathcal{L}[G]$ 

![[Pasted image 20240222190227.png]]

#caveat 
The overlap cases are determined by the values of $t$, but the integral limits are determined by where the limits are (this could also be a function of $t$)

![[Pasted image 20240222190551.png]]

## Unusual properties of convolutions

1) $f * 1 \neq f$
2) $f_{1} * (f_{2} * f_{3})= (f_{1} * f_{2}) * f_{3}$
3) If $f_{1} * f_{2} = c(t)$
   
   Then, $f_{1}(t-T_{1}) * f_{2}(t-T_{2}) = c(t-T_{1}-T_{2})$
4) $f(t)*\delta(t) = f(t)$
5) If durations of two functions are $T_{1}$ and $T_{2}$, then the duration of the convolution is $T_{1}+T_{2}$

# Convolution Table

![[Pasted image 20240628172245.png|800]]


# Geometric Meaning of Convolution

#geomean 

![[Convolution_of_spiky_function_with_box2.gif]]
![[Pasted image 20240628172728.png]]


# CrossCorrelation

$\psi(t) = f(t) * g(-t)$

This shows how much overlap is there between two signals, regardless is there is any temporal overlap

# AutoCorrelation

$\psi(t) = f(t) * f(-t)$

This shows how the function relates with itself after $t$ seconds of delay

# 2D Convolution

Suppose you have 2 [[Matrix]], $X \rightarrow M\times N$, and $H\rightarrow K\times L$

The output $Y\rightarrow (M+N-1) \times (N+L-1)$

Here, we flip the second matrix in a mirror line perpendicular to the main diagonal

Now, we create windows the size of $H$ matrix and then handle them

#comeback WTF, how to arrange the Y output from the windows

#elab 
Matrix inputs refer to [[Image Processing]]


