# Finding Remainders (Remainder Theorem & Modular Arithmetic)

---

# What is a Remainder?

When a number `N` is divided by a number `D`:

```text
N = D × Quotient + Remainder
```

where

```text
0 ≤ Remainder < D
```

Example:

```text
23 ÷ 5

5 × 4 = 20

23 − 20 = 3
```

Therefore,

```text
23 mod 5 = 3
```

---

# Core Modular Arithmetic Properties

## Addition Property

```text
(a + b) mod n

= [(a mod n) + (b mod n)] mod n
```

---

## Subtraction Property

```text
(a - b) mod n

= [(a mod n) - (b mod n)] mod n
```

---

## Multiplication Property

```text
(a × b) mod n

= [(a mod n) × (b mod n)] mod n
```

---

## Power Property

```text
(a^n) mod m
```

Reduce the base first and then use cyclicity.

---

# Solved Examples

## Example 1

Find the remainder when 23 is divided by 5.

```text
23 ÷ 5

5 × 4 = 20

23 − 20 = 3
```

**Answer:** 3

---

## Example 2

Find the remainder when 17 is divided by 6.

```text
17 ÷ 6

6 × 2 = 12

17 − 12 = 5
```

**Answer:** 5

---

## Example 3

Find the remainder when 86 is divided by 11.

```text
86 ÷ 11

11 × 7 = 77

86 − 77 = 9
```

**Answer:** 9

---

## Example 4

Find the remainder when:

```text
38 + 71 + 86
```

is divided by 16.

### Step 1

```text
38 mod 16 = 6

71 mod 16 = 7

86 mod 16 = 6
```

### Step 2

```text
6 + 7 + 6 = 19
```

### Step 3

```text
19 mod 16 = 3
```

**Answer:** 3

---

## Example 5

Find the remainder when:

```text
123 × 124 × 125
```

is divided by 9.

### Step 1

```text
123 mod 9 = 6

124 mod 9 = 7

125 mod 9 = 8
```

### Step 2

```text
6 × 7 × 8

= 42 × 8

= 336
```

### Step 3

```text
336 mod 9

9 × 37 = 333

336 − 333 = 3
```

**Answer:** 3

---

# Powers and Cyclicity

For large powers, find the repeating pattern (cycle).

Instead of calculating:

```text
a^n
```

find:

```text
n mod cycle_length
```

and use the corresponding value from the cycle.

---

## Example 6

Find the remainder when:

```text
7⁵
```

is divided by 4.

### Step 1

```text
7 mod 4 = 3
```

Therefore

```text
7⁵ mod 4

= 3⁵ mod 4
```

### Step 2

Observe the cycle

```text
3¹ = 3 → remainder 3

3² = 9 → remainder 1

3³ → remainder 3

3⁴ → remainder 1
```

Cycle:

```text
3, 1, 3, 1 ...
```

Power 5 is odd.

**Answer:** 3

---

## Example 7

Find the remainder when:

```text
2¹⁸
```

is divided by 5.

### Step 1

Cycle of powers of 2 modulo 5:

```text
2¹ = 2

2² = 4

2³ = 8 → 3

2⁴ = 16 → 1
```

Cycle:

```text
2, 4, 3, 1
```

Cycle Length:

```text
4
```

### Step 2

```text
18 mod 4 = 2
```

### Step 3

Take the 2nd element of the cycle.

```text
2, 4, 3, 1
   ↑
```

**Answer:** 4

---

## Example 8

Find the remainder when:

```text
7¹²⁹
```

is divided by 5.

### Step 1

```text
7 mod 5 = 2
```

Therefore

```text
7¹²⁹ mod 5

= 2¹²⁹ mod 5
```

### Step 2

Cycle:

```text
2, 4, 3, 1
```

Length:

```text
4
```

### Step 3

```text
129 mod 4 = 1
```

### Step 4

Take the 1st element of the cycle.

**Answer:** 2

---

## Example 9

Find the remainder when:

```text
5¹⁷
```

is divided by 5.

### Step 1

```text
5 mod 5 = 0
```

### Step 2

```text
0¹⁷ = 0
```

**Answer:** 0

---

## Example 10

Find the remainder when:

```text
2243¹⁶⁵
```

is divided by 5.

### Step 1

```text
2243 mod 5 = 3
```

Therefore

```text
2243¹⁶⁵ mod 5

= 3¹⁶⁵ mod 5
```

### Step 2

Observe cycle:

```text
3¹ = 3

3² = 9 → 4

3³ = 12 → 2

3⁴ = 6 → 1
```

Cycle:

```text
3, 4, 2, 1
```

Length:

```text
4
```

### Step 3

```text
165 mod 4 = 1
```

### Step 4

Take the 1st element.

**Answer:** 3

---

# Frequently Used Cycles

## Powers of 2 mod 5

```text
2, 4, 3, 1
```

Cycle Length = 4

---

## Powers of 3 mod 5

```text
3, 4, 2, 1
```

Cycle Length = 4

---

## Powers of 4 mod 5

```text
4, 1
```

Cycle Length = 2

---

## Powers of 7 mod 4

```text
3, 1
```

Cycle Length = 2

---

# Quick Tricks

## Division by 2

```text
Even → remainder 0

Odd → remainder 1
```

---

## Division by 5

Look at the last digit.

```text
0 → 0

1 → 1

2 → 2

3 → 3

4 → 4

5 → 0
```

---

## Division by 10

Remainder is the last digit.

Example:

```text
1237 mod 10 = 7
```

---

## Division by 9

Add the digits repeatedly.

Example:

```text
123

1 + 2 + 3 = 6

123 mod 9 = 6
```

---

## Division by 3

Add the digits.

Example:

```text
258

2 + 5 + 8 = 15

1 + 5 = 6

258 mod 3 = 0
```

---

# Aptitude Exam Shortcut

For questions of the form:

```text
aⁿ mod m
```

Always use:

```text
1. Reduce the base first.
2. Find the repeating cycle.
3. Find the cycle length.
4. Compute n mod cycle_length.
5. Pick the corresponding cycle value.
```

---

# Golden Formulas

```text
(a + b) mod n
=
[(a mod n) + (b mod n)] mod n
```

```text
(a - b) mod n
=
[(a mod n) - (b mod n)] mod n
```

```text
(a × b) mod n
=
[(a mod n) × (b mod n)] mod n
```

```text
(a^n) mod m
=
Use Cyclicity
```

---

# Interview / Aptitude Checklist

Before solving any remainder question, ask:

```text
✓ Is it direct division?

✓ Is it addition/subtraction?

✓ Is it multiplication?

✓ Is it a large power?

✓ Can I reduce the base first?

✓ Is there a repeating cycle?
```

If yes, use modular arithmetic and cyclicity instead of calculating the entire number.

---

# One-Line Summary

```text
Small Numbers  → Direct Division

Addition       → Add Remainders

Subtraction    → Subtract Remainders

Multiplication → Multiply Remainders

Large Powers   → Find Cycle & Use (Power mod Cycle Length)
```