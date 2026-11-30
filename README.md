# TOE-function

## 1. Introduction

The TOE function is a variable-order definability-based large number function created by me (caillou0410), a South Korean googologist, in November 2026. It is conjectured to surpass many existing large number functions.

## 2. Formal Definition

Let $\mathbb{N}$ denote the set of natural numbers, including zero.
For every positive integer $n$, let $L_n$ be the collection of admissible formulas satisfying the syntactic and type-theoretic restrictions described below.

### 2.1. Logical Symbols

The permitted primitive logical symbols are $$\forall,\ \exists,\ \neg,\ \land,\ \lor,\ \to,\ \leftrightarrow,\ =,\ \in$$.
First-order set variables, higher-order relation variables (including class variables), and the numerical constants specified in Section 2.2 are also permitted. Each primitive logical symbol, variable token, and numerical constant counts as one symbol.

Formulas are written in prefix notation. Parentheses, commas, and whitespace used solely for presentation are not counted as symbols and do not contribute to the formal syntax.

### 2.2. Numerical Constants

The permitted numerical constants in $L_n$ are $$0,1,2,\ldots,n$$
Each numerical constant counts as exactly one symbol.
Natural numbers are interpreted as von Neumann ordinals $$0=\varnothing$$, $$k+1=k\cup\lbrace k\rbrace$$.

Constants greater than $n$ are not permitted as primitive symbols. However, such numbers may be defined indirectly using admissible formulas.

### 2.3. Variables and Symbol Counting

Each variable occurrence counts as one symbol.
The index, logical order, and complete type signature of a variable are regarded as structural information associated with that variable token.

Variable indices have no independent mathematical interpretation and cannot be used to encode numerical constants or arbitrary mathematical objects.

Each quantifier and its bound variable count as two symbols in total.
An application of an r-ary relation variable contributes r + 1 symbols, including the relation variable itself.
No function symbols, function variables, or unexpanded mathematical abbreviations are permitted.

### 2.4. Logical Orders and Relation Types

First-order variables range over sets.

A relation type is specified by a nonempty finite tuple of argument types.

For a relation R with argument types $\tau_1,\ldots,\tau_r$, its logical order is defined recursively by
$$\mathrm{ord}(R)=1+\max_{1\leq i\leq r}\mathrm{ord}(\tau_i)$$.

The order of the type of sets is one.

Relations may accept arguments of different logical orders, provided that every argument type has strictly lower order than the relation itself.
Circular types and self-application are prohibited.
Every variable and relation type appearing in a formula of $L_n$ must have logical order at most n.
The arity of every relation type, including all recursively nested argument types, must not exceed n.

### 2.5. Atomic Formulas

The permitted atomic formulas are:

- Equality between objects of the same type.
- Set membership between first-order objects.
- Application of a relation variable to arguments matching its type signature.
Equality between relation objects is interpreted extensionally.

### 2.6. Admissible Formulas

A formula belongs to $L_n$ if and only if:

1. It is well-formed in the specified prefix language.
2. Its total symbol count does not exceed $n$.
3. Its maximum logical order does not exceed $n$.
4. Every relation type satisfies the arity restriction.
5. Every numerical constant belongs to $\lbrace 0,\ldots,n\rbrace$.
6. It has exactly one free variable, denoted by $x$, of first-order set type.

Formulas differing only by consistent renaming of bound variables, preserving their types and binding structure, are identified up to
alpha-equivalence.

## 3. Semantics

### 3.1. First-Order Domain

The first-order domain is the universe of all sets, denoted by $V$.
First-order quantifiers range over all sets rather than over a particular set-sized model of set theory.

### 3.2. Higher-Order Domains

Higher-order quantifiers are interpreted using full typed semantics.

Second-order variables range over all relations of their specified types on first-order objects.
Third-order variables may range over relations whose arguments include second-order objects.
This construction continues recursively through every permitted finite logical order.

Higher-order domains are not assumed to be ordinary sets belonging to $V$. Their existence and interpretation are provided by the external metatheory.

Classes are represented by unary second-order relations on the universe of sets.

### 3.3. Satisfaction

For an admissible formula $\varphi(x)\in L_n$, write

$$V\models_n\varphi(m)$$

to indicate that $\varphi(x)$ is satisfied under the specified full typed semantics when its free variable $x$ is assigned the natural number $m$.

The satisfaction notation is metatheoretical and is not a primitive symbol of the TOE language.

An admissible formula cannot directly invoke the TOE function or its own unrestricted satisfaction predicate.

## 4. The TOE Function

For every positive integer $n$, define
$$S_n=\lbrace m\in\mathbb{N}:\exists\varphi(x)\in L_n,\ \lbrace a\in\mathbb{N}:V\models_n\varphi(a)\rbrace=\lbrace m\rbrace\rbrace$$.

Thus, $S_n$ consists of the natural numbers uniquely specified among natural numbers by admissible formulas of $L_n$.
The TOE function is defined by
$$\mathrm{TOE}(n)=\max(S_n\cup\lbrace 0\rbrace)$$

with the additional convention:
$$\mathrm{TOE}(0)=0$$.

## 5. Metatheoretical Assumptions

The definition of TOE presupposes an external metatheory supporting:

1. ZFC set theory for first-order sets.
2. Extensionality for higher-order relation objects.
3. Full impredicative comprehension at every finite logical order.
4. Well-founded recursion respecting the hierarchy of types.
5. Tarskian satisfaction for every permitted finite-order language.
6. Compatibility of satisfaction between different finite-order language fragments.
7. Uniform metatheoretical access to these finite-order semantics.
8. Sufficient separation principles to form the sets of definable natural numbers.

The metatheory is distinguished from the object languages $L_n$.
The consistency of the complete metatheoretical specification is not established here.

## 6. Well-Definedness

For every fixed positive integer $n$, the restrictions on symbol count, logical order, relation arity, and numerical constants ensure that $L_n$ contains only finitely many formulas up to alpha-equivalence.

Each admissible formula uniquely specifies at most one natural number among the natural numbers. Therefore, $S_n\cup\lbrace 0\rbrace$ is finite and nonempty, and its maximum exists and is unique under the stipulated metatheoretical assumptions.

The finiteness of the permitted relation types follows recursively from the bounds on logical order and relation arity.

## 7. AETERINON
AETERINON is defined as:

$$\mathrm{AETERINON}=\mathrm{TOE}^{10}(120)$$

The superscript denotes functional iteration rather than exponentiation.
Equivalently:

$$
a_0=120
$$

$$
a_{k+1}=\mathrm{TOE}(a_k)
$$

$$
\mathrm{AETERINON}=a_{10}
$$

At each iteration, the previous output determines the next symbol budget, maximum logical order, and maximum relation arity.


## Acknowledgements and Authorship

The original TOE construction and the definition of AETERINON were developed by caillou0410 in November 2026.

AI-assisted tools were used during the development and preliminary investigation of this construction. Independent mathematical verification is encouraged.

The commit history of this repository provides a dated record of its publication and development.

Copyright © 2026 caillou0410. All rights reserved to the extent permitted by applicable law.
