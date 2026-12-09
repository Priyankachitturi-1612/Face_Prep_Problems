# Recursion
# 1. Factorial
```
def factorial(n):
    if n == 0 or n == 1:
        return 1
    else:
        return n * factorial(n - 1)


n = int(input())
print(factorial(n))
```

# 2.sum of n elements
```
def sum_n(n):
    if n == 1:
        return 1
    else:
        return n + sum_n(n - 1)


n = int(input())
print(sum_n(n))
```
# 3. fibonacci series
```
def fibonacci(n):
    if n == 0:
        return 0
    elif n == 1:
        return 1
    else:
        return fibonacci(n - 1) + fibonacci(n - 2)


n = int(input())
print(fibonacci(n))
```

