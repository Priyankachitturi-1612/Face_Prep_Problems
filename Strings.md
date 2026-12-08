## 1. Character Count
```
Sample Input 0

helloworld
10
l
Sample Output 0

3
Explanation 0

Here the given string is "helloworld" and the length of the string is 10 and the character whose count is to be found is "I". The number of times "I" occurs in the string is 3. Therefore, 3 is returned as the output.
```
# code
```
str  = input() 
n = int(input())
target = input()
count = 0 
for i in range(n):
    if str[i] == target:
        count += 1
print(count)
```

## 2. Lowercase character count
```
Sample Input 0

HelloWorld
10
Sample Output 0

elloorld 8
```
# code

# Approach-1
```
s = input()
n = int(input())

result = ""

for ch in s:
    if ch.islower():
        result += ch

print(result, len(result))
```
# Approach-2
```
s = input()
n = int(input())

result = ''.join([ch for ch in s if ch.islower()])

print(result, len(result))
```

## 3. Max Character count
````
Sample Input 0

trumpet
Sample Output 0

2
Explanation 0

The word "trumpet" has the letter 't' repeated 2 times, and all other letters appear only once.
The highest number of repeating letters is 2.
````
# code

```
str = input() 
max = 0
for i in range(len(str)):
    count = 0
    for j in range(len(str)):
        if str[i] == str[j]:
            count += 1
    if count > max:
        max = count 
print(max)
```

# 4. Data Compression for Server Log Optimization

```
Sample Input 1

xxxyyyzzzppqqqrrrss
Sample Output 1

srqpzyx
Explanation 1

The input string xxxyyyzzzppqqqrrrss is first compressed to sqrpzyx.
The compressed string is then reversed to give srqpzyx.
```

# Code
```
s = input()

a = ""

for i in range(len(s)):
    if i == 0 or s[i] != s[i-1]:
        a += s[i]

print(a[::-1])
```

# 5. Reversing Words 

```
Sample Input 0

Hello world
Sample Output 0

world Hello
Explanation 0

The words "Hello" and "world" have been reversed to "world Hello".
```

# Code

# Approach-1
```
s = input()

words = []
word = ""

for ch in s:
    if ch == ' ':
        words.append(word)
        word = ""
    else:
        word += ch

words.append(word)

for i in range(len(words)-1, -1, -1):
    print(words[i], end=" ")
```

# Approach-2
```
s = input()

word = ""
result = ""

for ch in s:
    if ch != ' ':
        word += ch
    else:
        result = word + " " + result
        word = ""

result = word + " " + result

print(result.strip())
```

# 6.Strings - Analyzing Sentence Complexity in Content Writing
```
Sample Input 
qlewldoaa life ace by fantasy

Sample Output 
11

Explanation 
qlewldoaa: Hard (more consonants than vowels)
life: Easy
ace: Easy
by: Hard (3 consecutive consonants)
fantasy: Hard (more consonants than vowels)
Calculating Difficulty Quotient:

Difficulty quotient = (5 * 3) - (2 * 2) = 15 - 4 = 11
```

```
s = input()

hard = 0
easy = 0

words = s.split()

for word in words:
    v = 0
    c = 0
    count = 0

    for ch in word:
        if ch in "aeiou":
            v += 1
            count = 0
        else:
            c += 1
            count += 1

        if count == 3:
            break

    if c > v or count == 3:
        hard += 1
    else:
        easy += 1

result = (5 * hard) - (2 * easy)

print(result)
```
## 7. Strings - Kindergarten Sentence Building
```
Sample Input 0

Knowledge is the greatest gift
Sample Output 0

9
```
## code
```
  s = input()

words = s.split()
max_count = 0

for word in words:
    count = 0

    for ch in word:
        if ch.isalpha():
            count += 1

    if count > max_count:
        max_count = count

print(max_count)

```
## 8. Strings - Seat Allocation Check for Graduation Ceremony
```
Sample Input 0

abcxyzgh
Sample Output 0

5
Explanation 0

In this input:

Letters a, b, c, g, and h are correctly positioned at 1, 2, 3, 7, and 8 respectively.
The rest of the letters are not in their correct positions.
```
## Code

```
s = input()

count = 0

for i in range(len(s)):
    if s[i].lower() == chr(97 + i):
        count += 1

print(count)
```

## 9.Strings - Name Entry
```
Sample Input 0

Lily
Johnson
Sample Output 0

lily JOHNSON
Explanation 0

Here the First Name is "Lily" and Last Name is "Johnson". On converting first name in lower case we get "lily" and on converting last name in uppercase we get "JOHNSON". Therefore, "lily JOHNSON" is returned as the output.
```
## code

```
F = input()
L = input()

F = F.lower()
L = L.upper()

print(F, L)
```
## 10.Strings - Encode the message
```
Sample Input 1

CleVer
221
Sample Output 1

Cl
Explanation 1

Here the given string is “CleVer”, the ASCII sum of all the character is 67 + 108 + 101 + 86 + 101 + 114 = 577. Now we will remove the characters in the following manner.
We will first remove the character ‘r’, and the sum will become 577 – 114 = 463.
Next we will remove the character ‘e’ and the sum will become 463 – 101 = 362.
Next we will remove the character ‘V’ and the sum will become 362 – 86 = 276
Then we will remove the character ‘e’ and the sum will become 276 – 101 = 175, which is less than 221.
Therefore, Cl is returned as the output.

```
## Code
```
s = input()
n = int(input())

total = 0

for ch in s:
    total += ord(ch)

while total > n and len(s) > 0:
    total -= ord(s[-1])
    s = s[:-1]

if total <= n:
    print(s)
else:
    print("")
```

