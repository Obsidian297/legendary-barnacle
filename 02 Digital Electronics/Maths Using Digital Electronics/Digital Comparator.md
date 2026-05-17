This is the [[Digital Circuit]] implementation of [[Feedback#Comparator|Comparator]]

For comparing 1 bit signals $A,B$

$$GT = A\bar{B}, LT = \bar{A}B$$


For comparing multiple [[Bits]] signals

- Compare the first bit
- Then iterate successively


For 2 bits, the logical expression for $A>B$ is

$$A_{1}\bar{B_{1}}+ (A_{1}\odot B_{1})(A_{0}\bar{B_{0}})$$
Where $\odot$ is the XNOR gate


For n bits, the logic grows

- Compare if the MSB is different
- If MSB are the same, compare the next bit

