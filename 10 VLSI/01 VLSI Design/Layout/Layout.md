Layout can be very time consuming. When we compare [[Digital Circuit]] to the [[Analog Design]], we see that digital deals with many more gate, whereas analog has around 100s of gates.

# Rules

Here are the rules:
- The wire track will be $4\lambda$, with $4\lambda$ spacing between other wire traces
- The well must surround transistor by 6$\lambda$ 
	- This means that there is 12$\lambda$ gap between two transistor types
	- This implies that there is room for one track
![[Pasted image 20250915193705.png]]


# Tricks

- We can share the SOURCE, DRAIN of two [[MOSFET]] provided that the current direction is the same

# Basics

## Layers

Here are the layers
1) Poly, which is used for the Gate
2) Substrate, which is the plain black layer
	- However, for more advanced processes, the substrate plays a more active role
3) N Well (N-)
4) P Well (P-)
	- This will typically not be seen is most processes, since the substrate will be P doped.
	- This is why NMOS in some processes need to have their body connected to a common potential
5) N Diffusion (N+)
6) P Diffusion (P+)

The difference between the Well and Diffusion is [[Doping]]

### Metal Layers

- There is a special top metal layer which is used for routing properties
- The other metal layers have fixed thickness, however, the top layer is thicker so that there is less resistance 
