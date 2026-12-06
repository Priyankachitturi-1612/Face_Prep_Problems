## Sum of Matrices
```
Sample Input 0

2 3
1 2 3
4 5 6
7 8 9
1 1 1
Sample Output 0

8 10 12 
5 6 7 
```


```
r, c = map(int, input().split())

a = []
b = []


for i in range(r):
    row = list(map(int, input().split()))
    a.append(row)


for i in range(r):
    row = list(map(int, input().split()))
    b.append(row)


for i in range(r):
    for j in range(c):
        print(a[i][j] + b[i][j], end=" ")
    print()
```


## Upper Triangular Matrix
```
Sample Input 0

3
1 2 3
0 1 2
0 0 1
Sample Output 0

Upper triangular matrix
Explanation 0

In this input, all elements below the diagonal are 0, hence it is an upper triangular matrix.
```

```
n = int(input())

a = []

for i in range(n):
    row = list(map(int, input().split()))
    a.append(row)

flag = 1

for i in range(n):
    for j in range(n):
        if i > j and a[i][j] != 0:
            flag = 0
            break

if flag == 1:
    print("Upper triangular matrix")
else:
    print("Not an Upper triangular matrix")
```
## Snake pattern 
```
Sample Input 0

3 4
1 2 3 4
5 6 7 8
9 10 11 12
Sample Output 0

1 2 3 4 8 7 6 5 9 10 11 12
```

```
m, n = map(int, input().split())

a = []

for i in range(m):
    row = list(map(int, input().split()))
    a.append(row)

for i in range(m):
    if i % 2 == 0:
        print(*a[i], end=" ")
    else:
        print(*a[i][::-1], end=" ")
```


## Largest element in row
```
Sample Input 0

3 4
5 3 8 6
2 9 4 7
1 6 3 8
Sample Output 0

8
9
8
```

```
m, n = map(int, input().split())

a = []

for i in range(m):
    row = list(map(int, input().split()))
    a.append(row)

for i in range(m):
    maximum = a[i][0]

    for j in range(n):
        if a[i][j] > maximum:
            maximum = a[i][j]

    print(maximum)
```


## Count of increasing order rows
```
Sample Input 0

4 5
10 20 30 40 50
15 10 5 0 -5
5 5 6 7 8
9 11 10 13 14

Sample Output 0

2
```

```
m, n = map(int, input().split())

a = []

for i in range(m):
    row = list(map(int, input().split()))
    a.append(row)

count = 0

for i in range(m):
    flag = 1

    for j in range(n - 1):
        if a[i][j] > a[i][j + 1]:
            flag = 0
            break

    if flag == 1:
        count += 1

print(count)
```

## Sum of Diagonal elements
```
Sample Input 0

3
5 2 3
8 6 4
1 9 7
Sample Output 0

18 10
Explanation 0

Input Matrix (Load Levels):

5 2 3

8 6 4

1 9 7

Primary Diagonal: 5+6+7=18

Secondary Diagonal: 3+6+1=10 Output

The program outputs 18 10, which represents the sum of the primary and secondary diagonals, respectively.
```

```
n = int(input())

a = []

for i in range(n):
    row = list(map(int, input().split()))
    a.append(row)

primary = 0
secondary = 0

for i in range(n):
    primary = primary + a[i][i]
    secondary = secondary + a[i][n-1-i]

print(primary, secondary)
```
