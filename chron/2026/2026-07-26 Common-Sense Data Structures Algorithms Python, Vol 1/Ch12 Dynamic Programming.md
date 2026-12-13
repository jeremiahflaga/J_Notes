---
v-1.0.0: 2026-12-11 | 
---

# CHAPTER 12: Dynamic Programming

## Unnecessary Recursive Calls

``` python
def max(array):
    if not array:
        return None

    if len(array) == 1:
        return array[0]

    if array[0] > max(array[1:]):
        return array[0]
    else:
        return max(array[1:])
```


## The Little Fix for Big O

``` python
def max(array):
    if not array:
        return None

    if len(array) == 1:
        return array[0]

    # Calculate the max of the remainder of the array
    # and store it inside a variable:
    max_of_remainder = max(array[1:])

    # Comparison of first number against this variable:
    if array[0] > max_of_remainder:
        return array[0]
    else:
        return max_of_remainder
```

The trick here is that we’re making each necessary function call once and
saving the result in a variable so that we don’t have to ever call that function
again.


## The Efficiency of Recursion

$O(2^N)$ vs O(N)


## Overlapping Subproblems


## Dynamic Programming Through Memoization

Dynamic programming is the process of optimizing recursive
problems that have overlapping subproblems.

Optimizing an algorithm with dynamic programming is typically accomplished with one of two techniques.

The first technique is something called **memoization**.

Essentially, memoization reduces recursive calls by remembering previously computed functions.

``` python
def fib(n, memo):

    if n == 0 or n == 1:
        return n

    if n not in memo:
        memo[n] = fib(n - 2, memo) + fib(n - 1, memo)

    return memo[n]

fib(6, {})
```


## Dynamic Programming Through Going Bottom-Up

The second technique, known as **going bottom-up**, is a lot less fancy and may
not even seem like a technique at all. All going bottom-up means is to ditch
recursion and use some other approach (like a loop) to solve the same problem.

dynamic programming means taking a problem **that could be solved recursively** and ensuring that it doesn’t make duplicate calls for overlapping subproblems

``` python
def fib(n):
    if n == 0:
        return 0

    a = 0
    b = 1

    for _ in range(1, n):
        a, b = b, a + b

    return b
```


### Memoization vs. Bottom-Up

It’s important to point out that even with memoization, recursion does carry
some extra overhead versus iteration. Specifically, with any recursion, the
computer needs to keep track of all the calls in a call stack, which consumes
memory. The memoization itself also requires the use of a hash table, which
will take up additional space on your computer as well.