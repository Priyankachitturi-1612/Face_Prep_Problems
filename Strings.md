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
