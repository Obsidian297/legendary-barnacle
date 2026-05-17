RSA (Rivast Shemir Adleman) Encryption algorithm is a [[cryptography]] algo, which is commonly implemented using [[Digital Circuit]]

# Algo

In the RSA algo, there are 2 pairs of numbers
- Encryption Key $(a,b)$
- Decryption Key $(c,b)$

When I send a message, I will use the encryption key.
- First, I will convert it to the appropriate [[Number Systems]], which comes out to $\alpha$
- Next, I will do $\alpha^{a} \text{ mod } b$, which gives me $\beta$

Now, the target will receive $\beta$

To get the answer back, the target will use the decryption key,  in the following way by doing $\beta^{c}\text{ mod } b$

This will give back $a$
# How it works

This is derived from something called the Euler Totient Formula

- Choose two prime numbers, $p,q$
- Take $N= p\times q$
- Find $\phi(N)$
	- This is a function that tell how many numbers don't share a common factor
	- This surprisingly comes out to be $(p-1)(q-1)$
- Choose $e$ so that it fits the following criteria
	- $1<e<\phi(n)$
	- $e$ is co-prime with $N, \phi(N)$
- Choose $d$ such that $(d\times e) \text{mod } \phi(N) = 1$

From this, we get the public and private key for RSA

