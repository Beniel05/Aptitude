# Unit Digit of Powers

## Quick Revision Order

```text
Basics
↓
Model 1 → Last digit = 0, 1, 5, 6

Model 2 → Last digit = 4, 9

Model 3 → Last digit = 2, 3, 7, 8
```

---

# Concept

The unit digit (ones digit) of a number is the last digit of that number.

### Examples

```text
9451 → Unit Digit = 1

245645 → Unit Digit = 5
```

When finding the unit digit of very large powers, we only focus on the last digit of the base.

---

# Model 1

## Applicable When Last Digit Is

```text
0, 1, 5, 6
```

### Rule

The unit digit remains the same for any positive power.

```text
0ⁿ = 0
1ⁿ = 1
5ⁿ = 5
6ⁿ = 6
```

Where n is any positive integer.

---

## Examples

### Example 1

```text
26¹³
```

Last digit = 6

```text
6¹³ = 6
```

Answer:

```text
6
```

---

### Example 2

```text
395⁵
```

Last digit = 5

```text
5⁵ = 5
```

Answer:

```text
5
```

---

### Example 3

```text
2311¹²⁴
```

Last digit = 1

```text
1¹²⁴ = 1
```

Answer:

```text
1
```

---

# Model 2

## Applicable When Last Digit Is

```text
4 or 9
```

These follow a cycle of 2.

---

## For 4

```text
4¹ = 4
4² = 16 → 6
4³ = 64 → 4
4⁴ = 256 → 6
```

Pattern:

```text
Odd Power  → 4
Even Power → 6
```

---

## For 9

```text
9¹ = 9
9² = 81 → 1
9³ = 729 → 9
9⁴ = 6561 → 1
```

Pattern:

```text
Odd Power  → 9
Even Power → 1
```

---

## Example

```text
249³³ + 254³⁶ + 256¹³³
```

Last digits:

```text
9³³ → 9 (odd)

4³⁶ → 6 (even)

6¹³³ → 6
```

Add:

```text
9 + 6 + 6 = 21
```

Unit digit:

```text
1
```

Answer:

```text
1
```

---

# Model 3

## Applicable When Last Digit Is

```text
2, 3, 7, 8
```

These follow a cycle of 4.

---

## Steps

### Step 1

Divide the power by 4.

### Step 2

Find the remainder.

### Step 3

Use the remainder as the effective power.

### Special Case

```text
If remainder = 0

Use power = 4
```

---

## Cycles

### For 2

```text
2¹ → 2
2² → 4
2³ → 8
2⁴ → 6
```

Cycle repeats.

---

### For 3

```text
3¹ → 3
3² → 9
3³ → 7
3⁴ → 1
```

Cycle repeats.

---

### For 7

```text
7¹ → 7
7² → 9
7³ → 3
7⁴ → 1
```

Cycle repeats.

---

### For 8

```text
8¹ → 8
8² → 4
8³ → 2
8⁴ → 6
```

Cycle repeats.

---

## Example 1

```text
212⁷⁹
```

Last digit:

```text
2
```

Power:

```text
79 ÷ 4
```

Remainder:

```text
3
```

Therefore:

```text
2³ = 8
```

Answer:

```text
8
```

---

## Example 2

```text
73⁵⁴
```

Last digit:

```text
3
```

Power:

```text
54 ÷ 4
```

Remainder:

```text
2
```

Therefore:

```text
3² = 9
```

Answer:

```text
9
```

---

## Example 3

```text
378⁴¹²⁵
```

Last digit:

```text
8
```

Only last two digits of the power matter:

```text
25 ÷ 4
```

Remainder:

```text
1
```

Therefore:

```text
8¹ = 8
```

Answer:

```text
8
```

---

## Example 4

```text
214⁶⁴
```

Last digit:

```text
4
```

64 is even.

For 4:

```text
Even Power → 6
```

Answer:

```text
6
```

---

# Important Observations

```text
0,1,5,6 → Always Same

4,9     → Cycle of 2

2,3,7,8 → Cycle of 4
```

---

# Quick Revision

```text
Model 1

0ⁿ = 0
1ⁿ = 1
5ⁿ = 5
6ⁿ = 6


Model 2

4
Odd  → 4
Even → 6

9
Odd  → 9
Even → 1


Model 3

2 → 2,4,8,6
3 → 3,9,7,1
7 → 7,9,3,1
8 → 8,4,2,6

Power ÷ 4

Remainder = Effective Power

If Remainder = 0
Use Power = 4
```
