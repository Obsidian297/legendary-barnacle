# Boolean Expressions

Assuming that we have two inputs, $A, B$ that correspond to to physical inputs

$\overline A$ refers to NOT 

$\land$ or $\cdot$ refers to AND operation

$\lor$  or $+$ refers to OR


Operations in a logic expression must be performed in the order:

1) NOT
2) AND
3) OR
# Properties of Boolean Algebra

On top of following the standard associative, distributive and commutative law, Boolean Algebra has the following properties:

1) Annulment Law
	1) $A \cdot 0 = 0$
	2) $A + 1 = 1$
2) Idempotent Law
	1) $A \cdot A = A$
	2) $A + A = A$
3) Complement Law
	1) $A + \overline A = 1$
	2) $A \cdot \overline A = 0$
4) Negation
	1) $\bar{\bar {A}} = A$
5) DeMorgan's Law
	1) $\overline{A \cdot B} = \overline A + \overline B$
	2) $\overline{A+B} = \overline A \cdot \overline B$

## Trick to Simplify

$$\bar A + A \cdot B = \bar A + B$$

$$X\cdot Y + \bar{X}\cdot Z + Y\cdot Z = X\cdot Y + \bar{X} \cdot Z$$
#caveat 
While simplifying the expression can be easier to understand, it distorts the info regarding the [[Logic Gates]] involved, as seen in [[Hazard]]
