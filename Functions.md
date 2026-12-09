## 1 Perfect Number
```
Sample Input 1

6
Sample Output 1

1
Explanation 1

The proper divisors of 6 are 1, 2, and 3. The sum of these divisors is 6, which is equal to the number itself. Hence, the number 6 is a perfect number, and the output is 1.
```
# Code
```
def detectPerfectNumber(n):
    total = 0

    for i in range(1, n):
        if n % i == 0:
            total += i

    if total == n:
        return 1
    else:
        return total


n = int(input())
print(detectPerfectNumber(n))
```
# 2 Calculating the Total of Unique Products Sold
```
Sample Input 0

8
2 5 4 7 9 2 4 8
Sample Output 0

29
Explanation 0

The product IDs 2 and 4 appear more than once, so they are not included in the sum.
The unique product IDs are 5, 7, 9, and 8. Their sum is 29.
```
# Code
```
def SumUniqueElements(arr, length):
    total = 0

    for i in range(length):
        count = 0

        for j in range(length):
            if arr[i] == arr[j]:
                count += 1

        if count == 1:
            total += arr[i]

    return total


length = int(input())
arr = list(map(int, input().split()))

print(SumUniqueElements(arr, length))

```

# 3.Finding the Leaders in Sales Data
```
Sample Input 1

4
33 7 28 14
Sample Output 1

75
Explanation 1

The leaders in the array are:

33 (since it is greater than 7, 28, and 14)
28 (since it is greater than 14)
14 (since it is the rightmost element)
The sum of the leaders is: 33 + 28 + 14 = 75.
```
# Code
```
def SumOfLeaders(arr, n):
    if arr is None or n == 0:
        return -1

    total = 0
    max_right = arr[n - 1]

    total += max_right

    for i in range(n - 2, -1, -1):
        if arr[i] > max_right:
            total += arr[i]
            max_right = arr[i]

    return total


n = int(input())
arr = list(map(int, input().split()))

print(SumOfLeaders(arr, n))
```

# 4.Secure Login System Password Validator
```
ample Input 0

aA1_67
Sample Output 0

1
Explanation 0

The password aA1_67 is valid because:

It is at least 4 characters long.
It contains at least one numeric digit (1).
It contains at least one uppercase letter (A).
It does not contain spaces or /.
The first character is not a number.
```
# Code
```
def CheckPassword(s, n):

    if n < 4:
        return 0

    if s[0].isdigit():
        return 0

    digit = False
    upper = False

    for ch in s:
        if ch.isdigit():
            digit = True

        if ch.isupper():
            upper = True

        if ch == ' ' or ch == '/':
            return 0

    if digit and upper:
        return 1
    else:
        return 0


s = input()
print(CheckPassword(s, len(s)))
```

# 5.Efficient Budget Allocation for Project Expenses

```
Sample Input 1

274695
Sample Output 1

21
Explanation 1

Sum of odd digits: 7 + 9 + 5 = 21
Sum of even digits: 2 + 4 + 6 = 12
Since the sum of odd digits is greater, the output is 21.
```

# Code
```
def OddEvenSum(num):
    odd_sum = 0
    even_sum = 0

    while num > 0:
        digit = num % 10

        if digit % 2 == 0:
            even_sum += digit
        else:
            odd_sum += digit

        num = num // 10

    return max(odd_sum, even_sum)


num = int(input())
print(OddEvenSum(num))
```

# 6.Switching Letters in a Text
```
Sample Input 0

apples
a
p
Sample Output 0

paales
Explanation 0

In the string "apples", every occurrence of 'a' is replaced with 'p', and every occurrence of 'p' is replaced with 'a', resulting in "paales".
```
# Code
```
def replaceCharacter(s, n, ch1, ch2):

    if n == 0:
        return None

    result = ""

    for ch in s:
        if ch == ch1:
            result += ch2
        elif ch == ch2:
            result += ch1
        else:
            result += ch

    return result


s = input()
ch1 = input()
ch2 = input()

print(replaceCharacter(s, len(s), ch1, ch2))
```







