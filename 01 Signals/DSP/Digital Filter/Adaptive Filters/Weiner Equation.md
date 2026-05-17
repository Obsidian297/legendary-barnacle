Here, we are dealing with [[Random Process#Linear Estimator|linear estimator]], trying to minimise the [[Linear Regression#Error Minimisation|error]]

We will be taking the error, $e = d[n] - \hat{d}[n]$, and taking the square, after which, we will be taking the derivative

$$\hat{d}[n] = \textbf{w}^{T}y[n]$$

We get $E[e^{2}[n]] = \sigma_{d}^{2}-2\textbf{w}^{T}\textbf{r}_{dy}+\textbf{w}^{T}R_{y}\textbf{w}$

Where 

- $\sigma_{d}^{2}$ is the variance of the signal
- $\textbf{w}$ is the filter weight
- $r_{dy}$ is the [[Random Process#Correlation Matrix|correlation]] between $d,y$
- $\textbf{h}$ is the [[Filter]]
- $d$ is our actual [[Random Process]]
- $\hat{d}$ is our estimate

![[Pasted image 20250330213846.png]]

Now, following the [[Matrix#Matrix Cookbook|Matrix Cookbook]], 

$$\textbf{w}_{opt} = R_{Y}^{-1}\textbf{r}_{dy}$$
When handling [[Random Process#Complex Random Variables|complex random variables]], we will be using the [[Hermitian]]

When dealing with the Weiner equation, we are dealing with the [[Expectation]], not the actual values
 
$$e_{min}=\sigma_{d}^{2} - \textbf{w}_{opt}^{T}\textbf{r}_{dy}$$

$$e = e_{min}+ \Delta \textbf{w}^{T}R_{Y}\Delta \textbf{w}$$

Where $\Delta\textbf{w} = w_{opt}-w$

# Relation with [[Orthogonality]]

$$E[ey^{H}] = 0$$

Under observation, the error is orthogonal to the input signal.

It can also mean that the input and error vectors are uncorrelated

The set of random variables with zero mean and finite variance form a [[Vector Space]], where the [[Dot Product]] is valid

# Inverting $R_{Y}$

We need to find the [[Inverse of Matrix]] $R_{Y} = E[YY^{H}]$

This is one of the main concerns of [[Adaptive Filter]], how to update the correlation matrix of the observation [[Signals]]

We will be following [[Linear Regression#Gradient Descent|Gradient Descent]] to update the weights instead of finding the inverse each time

$$w_{i+1} = w_{i}-\frac{1}{2}\mu\nabla_{w_i} e_{i}$$

$$\nabla_{w_{i}}e = \nabla_{w_{i}}(\sigma_{d}^{2} -2\textbf{w}^{T}\textbf{r}_{dy} + \textbf{w}^{T}R_{Y}\textbf{w}) = -2\textbf{r}_{dy}+2R_{Y}\textbf{w}$$
$$w_{i+1}= w_{i}+ \mu(\textbf{r}_{dy}-R_{Y}\textbf{w})$$

Given the fact that

- The final iteration will be $$w_{opt} = (I-\mu R_{y})w_{opt}+\mu r_{dy}$$
- The first iteration will be $$w_{1} = (I-\mu R_{y})w_{o}+\mu r_{dy}$$
Using recursive approach, we get 

$$\Delta w_{i}= (I-\mu R_{Y})^{i}\Delta w_{o}$$

Where the difference is taken with the optimal filter weights

This tells us that the closer $(1-\mu R_{Y})$ is to 0, the sooner it will converge

# Convergence

Using [[Hermitian#Schur Decomposition|Schur Decomposition]], we will perform [[Diagonalisation]]

$R_{Y}=QDQ^{T}$


$$\Delta \textbf{w}_{i+1} = Q(I-\mu D )Q^{T}\Delta \textbf{w}_{i}$$

Using the properties of Hermitian, pre-multiplying both sides by $Q^{T}$ and calling $\textbf{v}_{i} = Q^{T}\Delta \textbf{w}_{i}$

$$\textbf{v}_{i+1} = (I-\mu D)\textbf{v}_{i}$$

This is just multiplying the previous iteration with a constant quantity

$$\textbf{v}_{i} = (I-\mu D)^{i}\textbf{v}_{o}$$
For [[Convergence]], we want $$0<\mu<\frac{2}{\lambda_{max}}$$
Where $\lambda_{max}$ is the largest [[Eigenvector|eigenvalue]]

If we look at the modified error function

$$e_{i}=e_{min}+ \Sigma_{k=1}^{p} \lambda_{k}(1-\mu\lambda_{k})^{2k} |v_{o}^{(k)} |^2$$

This tells us that the total error is contributed by each mode. The larger the value of the mode, the quicker it will decay to 0.

Fastest convergence will occur in the intersection of the lines $\frac{1}{\lambda_{max}}, \frac{1}{\lambda_{min}}$ 

![[Pasted image 20250330230859.png]]

IE, $$\mu = \frac{2}{\lambda_{min}+\lambda_{max}}$$


