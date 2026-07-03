# Finding Remainders - Additional Practice Problems

This chapter contains aptitude-style questions frequently asked in placement exams such as:

- TCS
- Infosys
- Wipro
- Cognizant
- Accenture
- Capgemini
- HCL

Questions are arranged from Easy → Medium → Placement Level.

---

# Easy Level

## Example 1

Find the remainder when:

```text
999999
```

is divided by 2.

### Solution

Last digit = 9

```text
Odd Number → Remainder = 1
```

**Answer = 1**

---

## Example 2

Find the remainder when:

```text
4567
```

is divided by 3.

### Solution

```text
4 + 5 + 6 + 7

= 22
```

```text
22 mod 3 = 1
```

**Answer = 1**

---

## Example 3

Find the remainder when:

```text
12345
```

is divided by 9.

### Solution

```text
1 + 2 + 3 + 4 + 5

= 15
```

```text
15 mod 9 = 6
```

**Answer = 6**

---

## Example 4

Find the remainder when:

```text
987654
```

is divided by 10.

### Solution

Last digit = 4

**Answer = 4**

---

## Example 5

Find the remainder when:

```text
123
```

is divided by 11.

### Solution

```text
11 × 11 = 121

123 − 121 = 2
```

**Answer = 2**

---

# Medium Level

## Example 6

Find the remainder when:

```text
3^100
```

is divided by 2.

### Solution

```text
3 mod 2 = 1

1^100 = 1
```

**Answer = 1**

---

## Example 7

Find the remainder when:

```text
2^50
```

is divided by 3.

### Solution

Cycle:

```text
2^1 = 2

2^2 = 1

2^3 = 2

2^4 = 1
```

Cycle:

```text
2, 1
```

Cycle Length:

```text
2
```

```text
50 mod 2 = 0
```

Take 2nd value.

**Answer = 1**

---

## Example 8

Find the remainder when:

```text
13^25
```

is divided by 5.

### Step 1

```text
13 mod 5 = 3
```

### Step 2

Cycle:

```text
3, 4, 2, 1
```

Cycle Length:

```text
4
```

### Step 3

```text
25 mod 4 = 1
```

Take 1st value.

**Answer = 3**

---

## Example 9

Find the remainder when:

```text
5^11
```

is divided by 8.

### Solution

```text
5^1 = 5

5^2 = 1

5^3 = 5

5^4 = 1
```

Cycle:

```text
5, 1
```

Length:

```text
2
```

```text
11 mod 2 = 1
```

Take 1st value.

**Answer = 5**

---

## Example 10

Find the remainder when:

```text
2^100
```

is divided by 9.

### Solution

Cycle:

```text
2
4
8
7
5
1
```

Length:

```text
6
```

```text
100 mod 6 = 4
```

Take 4th value.

**Answer = 7**

---

# Placement Level

## Example 11

Find the remainder when:

```text
3^20
```

is divided by 7.

### Solution

Cycle:

```text
3
2
6
4
5
1
```

Length:

```text
6
```

```text
20 mod 6 = 2
```

Take 2nd value.

**Answer = 2**

---

## Example 12

Find the remainder when:

```text
7^20
```

is divided by 11.

### Solution

Cycle:

```text
7
5
2
3
10
4
6
9
8
1
```

Length:

```text
10
```

```text
20 mod 10 = 0
```

Take last value.

**Answer = 1**

---

## Example 13

Find the remainder when:

```text
(87 × 94 × 76)
```

is divided by 5.

### Solution

```text
87 mod 5 = 2

94 mod 5 = 4

76 mod 5 = 1
```

```text
2 × 4 × 1

= 8
```

```text
8 mod 5 = 3
```

**Answer = 3**

---

## Example 14

Find the remainder when:

```text
(123 + 456 + 789)
```

is divided by 7.

### Solution

```text
123 mod 7 = 4

456 mod 7 = 1

789 mod 7 = 5
```

```text
4 + 1 + 5

= 10
```

```text
10 mod 7 = 3
```

**Answer = 3**

---

## Example 15

Find the remainder when:

```text
(125 × 126 × 127)
```

is divided by 7.

### Solution

```text
125 mod 7 = 6

126 mod 7 = 0

127 mod 7 = 1
```

```text
6 × 0 × 1 = 0
```

**Answer = 0**

---

## Example 16

Find the remainder when:

```text
(99^99)
```

is divided by 5.

### Solution

```text
99 mod 5 = 4
```

Cycle:

```text
4, 1
```

Length:

```text
2
```

```text
99 mod 2 = 1
```

Take 1st value.

**Answer = 4**

---

## Example 17

Find the remainder when:

```text
(222^222)
```

is divided by 3.

### Solution

```text
222 mod 3 = 0
```

```text
0^222 = 0
```

**Answer = 0**

---

## Example 18

Find the remainder when:

```text
(17^50)
```

is divided by 4.

### Solution

```text
17 mod 4 = 1
```

```text
1^50 = 1
```

**Answer = 1**

---

## Example 19

Find the remainder when:

```text
(15^25)
```

is divided by 7.

### Solution

```text
15 mod 7 = 1
```

```text
1^25 = 1
```

**Answer = 1**

---

## Example 20

Find the remainder when:

```text
(23^51)
```

is divided by 11.

### Solution

```text
23 mod 11 = 1
```

```text
1^51 = 1
```

**Answer = 1**

---

# Most Important Cycles To Memorize

## Mod 5

### Powers of 2

```text
2, 4, 3, 1
```

Length = 4

### Powers of 3

```text
3, 4, 2, 1
```

Length = 4

### Powers of 4

```text
4, 1
```

Length = 2

---

## Mod 7

### Powers of 3

```text
3, 2, 6, 4, 5, 1
```

Length = 6

---

## Mod 8

### Powers of 5

```text
5, 1
```

Length = 2

---

## Mod 9

### Powers of 2

```text
2, 4, 8, 7, 5, 1
```

Length = 6

---

## Mod 11

### Powers of 7

```text
7, 5, 2, 3, 10, 4, 6, 9, 8, 1
```

Length = 10

---

# 5-Step Method For Every Aptitude Question

```text
Step 1:
Reduce the base.

Step 2:
Find the repeating cycle.

Step 3:
Find the cycle length.

Step 4:
Compute:

Power mod Cycle Length

Step 5:
Pick the corresponding cycle value.
```

---

# Golden Rule

```text
Small Numbers
→ Direct Division

Addition
→ Add Remainders

Subtraction
→ Subtract Remainders

Multiplication
→ Multiply Remainders

Large Powers
→ Use Cyclicity
```

By mastering the examples in Part 1 and Part 2, you'll be able to solve most remainder questions seen in placement aptitude rounds.