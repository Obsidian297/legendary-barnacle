# Important Terms

- Plaintext: The input
- Cipher text: The encrypted message
- Substitution: Changing a character for another
- Permutation: Shifting around bits
- Cryptography Function:
$$f(P_{i}, K) = C_{i}$$


 - If the same key is used for both enc/dec, that is called a symmetric key scheme. 
 - Key Space: The possible combination of replacement arrays

# Block Cypher

Here, we replace a block of N bits from the plaintext with a block of N [[Bits]] from the ciphertext

## Feistel Structure

## Encryption

Here, we divide the input into two halves for encryption.

Inputs are $LE_{i-1}, RE_{i-1}, K_{i}$ and the outputs are $LE_{i}, RE_{i}$

The previous round's right half becomes the new left half, which is $LE_{i} = RE_{i-1}$

We evaluate the Feistel function using the $RE_{i-1}, K_{i}$, which gives us

$RE_{i} = LE_{i-1} \oplus F(RE_{i-1}, K_{i})$

If 16 rounds of encryption are used, the output block will have $RE_{16}$ as the left half and $LE_{16}$ as the right half

## Decryption

Here, we use the same process as we did in encryption, just that we reverse the order of the keys

We set $LD_{0} = RE_{16}$, $RD_{0} = LE_{16} = RE_{15}$

We see how the decryption process is independent of the Feistel Function. This is because [[Logic Gates#XOR|XOR]] doesn't destroy information

# DES Algorithm

It uses a 56 bit encryption generator and 16 rounds of encryption/decryption as used in Feistel structures.

The key is specified as 8 bytes, where each byte has a parity bit.

Here, they use a larger Feistel function, which involves
1) Expansion Permutation
2) XORing with Round Key
3) Substitution 
4) Permutation 

## Expansion 

Here, the 32 bit input from the right half is expanded into 48 [[Bits]]. For this, the 32 bits of the input are divided into 8 nibbles of 4 bits each.

We add the start bit of the next nibble to the end of each nibble and the end bit of the previous nibble before the beginning of the nibble. Thus, each nibble is expanded into 6 bits.

## Round Key Generation

The key generator is provided as a block of 8 bytes. These bits are indexed from 0 to 63.

Before generating round keys, these bits are permuted

#comeback 

## Transition to AES

After 22 years of widespread use, DES encryption was broken using specially designed parallel hardware.

Now, triple DES is use, where DES is applied 3 times consecutively.

However, a newer standard, the AES is replacing DES.

It is byte oriented, rather than bit scrambling and substitution.

# Key Distribution Problem

If there are N users using secret key encryption, each user pair has to have distinct keys.

Thus, there needs to of the order $N^{2}$ keys.

The public key distribution makes this into a $2N$ system

Each user has a public and private key.
- The public key is made as public as possible
- The private key is burned into the machine

The public key will be used for encryption, while the private key will be used for decryption

## Advantages of RKI

1) Envelope Function
2) Authentication
	1) This is used to the authenticate the veracity of the user
	2) This can be done using the challenge-response system
		1) Here, a number is sent to another person, and then resent to the original person. If everyone has the right public and private keys, the final number will be the same as the original numeber
3) Certification
	1) This is used to establish the public key of a user. 
	2) An agency will encrypt it using their private key, allowing anyone to verify the certificate
4) Content Undeniability
