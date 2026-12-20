---
layout: post
title: Finding Prime Numbers Using Python
image: "/posts/prime-finder-image.png"
tags: [Python, Data Structures]
---

This Python program finds all the prime numbers between 2 and an upper bound chosen by the user.

# Table of Contents

- [00. Project Overview](#project-overview)
- [01. The Data Structures](#data-structures)
- [02. The Function](#the-function)
- [03. Handling User Input](#user-input)
- [04. Efficiency and Learnings](#learnings)

___

# 00. Project Overview <a name="project-overview"></a>

A prime number is a whole number greater than 1. Its only divisors are 1 and itself. Instead of testing each number for divisors, this program works by elimination. Take the smallest remaining number, which must be prime, and remove all its multiples.
___

# 01. The Data Structures <a name="data-structures"></a>

```python
my_set = set(range(2,n+1))
prime_list = []
```

Candidates are stored in a set because the main task is removing many numbers. A set can find and remove a value in roughly constant time, while a list must search for it and then shift the items after it.

Primes are stored in a list, which keeps them in the order they were found.

___

# 02. The Function <a name="the-function"></a>

```python
def prime_finder(n):
    my_set = set(range(2,n+1))
    prime_list = []

    while my_set:
        prime = min(my_set)
        multiples = range(prime*2,n+1,prime)
        my_set.remove(prime)
        my_set.difference_update(multiples)
        prime_list.append(prime)

    return prime_list
```

Each pass of the loop has four steps:

1. Find the smallest remaining number with `min()`. Every smaller prime has already removed its multiples, so this number must be prime.
2. Build a set of its multiples.
3. Remove the smallest number from the set and add it to the list.
4. Remove all of those multiples at once with `difference_update`.

I use `min()` instead of `pop()` because sets are unordered, so `pop()` does not guarantee the smallest value will come out first.

The function returns the list and leaves printing to the calling code, so the result can be reused.

___

# 03. Handling User Input <a name="user-input"></a>

```python
while True:
    try:
        n = int(input("Please enter the upper range to be checked. "))
    except ValueError:
        print("Not a valid input. Please enter an integer.")
        continue
    else:
        if n < 2:
            print("Please enter an integer greater than or equal to 2.")
            continue
    break

prime_list = prime_finder(n)
prime_count = len(prime_list)
prime_max = max(prime_list)
print(f"There are {prime_count} primes between 2 and {n}, of which the maximum is {prime_max}.")
```

The loop repeats until it gets a valid value. `try` and `except` catch non-integer input such as text or a decimal, and a second check rejects numbers below 2, since that range has no primes and `max()` would fail on an empty list.

For 10,000, it reports 1,229 primes, largest 9973.

___

# 04. Efficiency and Learnings <a name="learnings"></a>

The downside of using `min()` is that it has to scan through the whole set on each pass, so it's slower than `pop()`. `pop()` will usually take out the lowest element from a set. But sets are unordered by definition, so we can't be 100% sure it'll do that every time. I guess that's the trade-off with this method.


