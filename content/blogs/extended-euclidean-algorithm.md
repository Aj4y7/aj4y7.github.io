+++
date = '2025-12-19T12:00:00+00:00'
draft = false
title = "Extended Euclidean Algorithm: Deriving Bézout's Coefficients"
tags = ["algorithms", "number-theory", "cpp"]
categories = ["article"]
summary = "Derivation and C++ implementation of the extended Euclidean algorithm and Bézout coefficients."
math = true
+++

# Extended Euclidean Algorithm

## Prerequisites

To understand this article, you should be familiar with:

- **Standard Euclidean Algorithm**: The basic algorithm for finding the Greatest Common Divisor (GCD) of two integers using the property that $\gcd(a, b) = \gcd(b, a \bmod b)$.
- **Basic Number Theory**: Understanding of divisibility, GCD, and modular arithmetic.
- **Recursion**: Comfort with recursive algorithms and how they unwind.

## Overview

The Standard Euclidean Algorithm is used to find the Greatest Common Divisor (GCD) of two numbers. However, for many applications in number theory and competitive programming (like finding modular inverses), we need to find the integer coefficients that satisfy **Bézout's Identity**.

## Bézout's Identity

Bézout's identity states that for any non-zero integers $a$ and $b$, there exist integers $x$ and $y$ such that:

$$
ax + by = \gcd(a, b)
$$

Our goal is to find the pair $(x, y)$. We can achieve this by extending the Euclidean algorithm.

## Derivation

### 1. The Base Case

In the standard Euclidean algorithm, the recursion stops when $b = 0$. At this point, we have:

$$
\gcd(a, 0) = a
$$

Substituting these into the equation $ax + by = \gcd(a, b)$, we get:

$$
a \cdot 1 + 0 \cdot 0 = a
$$

Thus, for the base case, $x = 1$ and $y = 0$.

### 2. The Recursive Step

Let us assume we have found the coefficients $(x_1, y_1)$ for the recursive call with the pair $(b, a \bmod b)$. This satisfies the equation:

$$
b \cdot x_1 + (a \bmod b) \cdot y_1 = \gcd(b, a \bmod b) = \gcd(a, b)
$$

We want to find the pair $(x, y)$ for the original inputs $(a, b)$ such that:

$$
a \cdot x + b \cdot y = \gcd(a, b)
$$

#### Proving the Modulo Identity

We can represent $a \bmod b$ using integer division. By **Euclid's Division Lemma**, for integers $a$ and $b$ ($b > 0$), there exist unique integers $q$ (quotient) and $r$ (remainder) such that:

$$
a = b \cdot q + r, \quad \text{where} \quad 0 \leq r < b
$$

Here, $r = a \bmod b$ and $q = \lfloor \frac{a}{b} \rfloor$. Rearranging for $r$:

$$
a \bmod b = a - \left\lfloor \frac{a}{b} \right\rfloor \cdot b
$$

Substituting this into our recursive equation:

$$
\gcd(a, b) = b \cdot x_1 + \left( a - \left\lfloor \frac{a}{b} \right\rfloor \cdot b \right) \cdot y_1
$$

Expanding and regrouping terms by $a$ and $b$:

$$
\gcd(a, b) = a \cdot y_1 + b \cdot \left( x_1 - y_1 \cdot \left\lfloor \frac{a}{b} \right\rfloor \right)
$$

### 3. Comparing Coefficients

By comparing this rearranged equation with our target form $a \cdot x + b \cdot y = \gcd(a, b)$, we obtain the recurrence relations:

$$
x = y_1
$$

$$
y = x_1 - y_1 \cdot \left\lfloor \frac{a}{b} \right\rfloor
$$

## Implementation

Below is the C++ implementation. We use pass-by-reference to update `x` and `y` cleanly as the recursion unwinds.

```cpp
#include <iostream>

long long extendedGCD(long long a, long long b, long long& x, long long& y) {
    if (b == 0) {
        x = 1;
        y = 0;
        return a;
    }

    long long x1, y1;
    long long d = extendedGCD(b, a % b, x1, y1);

    x = y1;
    y = x1 - y1 * (a / b);

    return d;
}
```

## Applications

The Extended Euclidean Algorithm has numerous critical applications across computer science and mathematics:

- Finding Modular Multiplicative Inverses
- Solving Linear Diophantine Equations
- The Chinese Remainder Theorem
- Combinatorial Optimization and Integer Linear Programming
