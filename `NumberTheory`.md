# `NumberTheory`

## `GCD`

The `GCD` module computes the greatest common divisor for a *list* of integers. The following algorithms have been implemented:
* `Euclid`
* `Binary` (aliases are `Stein` and `BinaryEuclid`)

### Examples

Using `Euclid`

```python
>>> from RecreationalMath.NumberTheory.GCD import Euclid
>>> l = [54, 18, 24]
>>> Euclid(l)
6
>>> l = [0, 12]
>>> Euclid(l)
12
>>> l = [12, 0]
>>> Euclid(l)
12
>>> l = [0, 0]
>>> Euclid(l)
0
>>> 
```
Using `Binary` and its aliases

```python
>>> from RecreationalMath.NumberTheory.GCD import Binary, Stein, BinaryEuclid
>>> l = [54, 18, 24]
>>> Binary(l), Stein(l), BinaryEuclid(l)
(6, 6, 6)
>>> l = [0, 12]
>>> Binary(l), Stein(l), BinaryEuclid(l)
(12, 12, 12)
>>> l = [12, 0]
>>> Binary(l), Stein(l), BinaryEuclid(l)
(12, 12, 12)
>>> l = [0, 0]
>>> Binary(l), Stein(l), BinaryEuclid(l)
(0, 0, 0)
>>> 
```