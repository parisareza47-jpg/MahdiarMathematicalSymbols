Mahdiar's Mathematical Symbols

Official Mathematical Specification — Version 1.0

Author: Mahdiar
Status: Proposed mathematical notation
Version: 1.0
Date: December 11, 2026


---

1. Division Times — ⋇

Definition

For nonzero numbers X and Y:

X ⋇ Y = ((X × Y) / X) ÷ ((Y × X) / Y)

Simplifying:

X ⋇ Y = Y / X

Example

6 ⋇ 3 = ((6 × 3) / 6) ÷ ((3 × 6) / 3)

6 ⋇ 3 = 3 ÷ 6

6 ⋇ 3 = 0.5

Domain

The operation is defined for X ≠ 0 and Y ≠ 0, over the real numbers.

Unicode information

⋇ is an existing Unicode character, U+22C7, named DIVISION TIMES. This specification assigns it a particular mathematical definition. Its relationship to existing mathematical uses requires further investigation.


---

2. There Always Exists — E

Definition

E expresses that every element of a specified set satisfies a given condition.

General notation:

E x ∈ A : P(x)

This means that every element x in set A satisfies condition P(x).

Example

Let:

A = {2, 4, 6}

E x ∈ A : x mod 2 = 0

This statement is TRUE because every element of A is even.

Purpose

E provides dedicated notation for expressing that a condition holds for every element of a set.


---

3. There Not Always Exists — E̸

Definition

E̸ expresses that at least one element of a specified set does NOT satisfy a given condition.

General notation:

E̸ x ∈ A : P(x)

This means that at least one element x in set A does not satisfy condition P(x).

Example

Let:

A = {2, 4, 6}

E̸ x ∈ A : x > 4

This statement is TRUE because 2 and 4 do not satisfy x > 4.

Important distinction

E̸ does NOT mean that no elements satisfy the condition.

It means that at least one element fails the condition.

Purpose

E̸ provides dedicated notation for expressing that a condition does not hold for every element of a set.


---

4. Absolutely Equal To — 𝍤

Proposed mathematical meaning

𝍤 represents a relationship in which two mathematical expressions are exactly equal in every mathematical sense, with a stronger requirement than ordinary equality.

Notation

A 𝍤 B

Interpretation

The relationship is intended to express absolute mathematical equality rather than merely ordinary equality.

Mathematical requirements

To establish this as a rigorous mathematical relation, its additional requirements must be specified.

Questions to investigate:

- Is 𝍤 defined for numbers, expressions, functions, or mathematical structures?
- Which properties must hold?
- Is it symmetric and transitive?
- What makes it different from ordinary equality?

Unicode information

𝍤 is an existing Unicode character. Its encoded identity and established meaning must be distinguished from the mathematical meaning proposed here.


---

5. Research and Publication

These symbols and definitions are presented as a mathematical proposal.

Their notation, mathematical properties, and relationship to existing literature must be examined before claims of originality or adoption can be made.

This specification provides a foundation for mathematical discussion, testing, and future development.

End of Official Specification 1.0
