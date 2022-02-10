# PrimeGenerators

## Sieves

### `Eratosthenes(n)`

This uses the Eratosthenes sieve algorithm to search for primes less than or equal to an integer `n`. This is a generator.

Using `Eratosthenes`

```python
>>> from RecreationalMath.NumberTheory.PrimeGenerators import Eratosthenes
>>> g = Eratosthenes(100) 
>>> [i for i in g] # all the computed primes have been yielded 
[2, 3, 5, 7, 11, 13, 17, 19, 23, 29, 31, 37, 41, 43, 47, 53, 59, 61, 67, 71, 73, 79, 83, 89, 97]
>>> [i for i in g] # g will not yield anything more. Let's check.
[]
>>> a = [i for i in Eratosthenes(100)] # a will have all primes less than or equal to 100. There are 25 in all. Let's find out.
>>> a
[2, 3, 5, 7, 11, 13, 17, 19, 23, 29, 31, 37, 41, 43, 47, 53, 59, 61, 67, 71, 73, 79, 83, 89, 97]
>>> len(a)
25
>>> a = [i for i in Eratosthenes(1000)]; len(a) # There are 168 primes below 1000.
168
>>> a = [i for i in Eratosthenes(10000)]; len(a) # There are 1229 primes below 10000.
1229
>>> a = [i for i in Eratosthenes(100000)]; len(a) #  # There are 9592 primes below 100000.
9592
>>> 
```