
## Exercise 1.Reverse a String Using Negative Index in a Loop

Write a function reverse_string(text) that takes a string text and returns a new string that is the reverse of text.

```python

text = "Hello Baby"
reverseText = ""
for index in range (1, len (text) + 1):
    reverseText += text [-index]
print(reversetext)
```

## Exercise 2. reverse of text

Write a function reverse_string(text) that takes a string text and returns a new string that is the reverse of text.

```python
text = "hello Baby"
lastIndex =len (text) - 1
reverseText = ""

for index in range (len (text)):
    reverseText += text [lastIndex - index]

print(recerseText)
```

## Exercise 3. Find Indices of Odd Numbers in a List

Write a Python program that iterates through a list of integers and collects the indices of all odd numbers into a new list.

```python
arr = [5, 7, 8, 4, 3]
indextOfOdd = []
for i in range (len (arr)):
    if arr [i] %2 == 1:
        indexOfOdd.append(i)
print(indexOfOdd)

```

## Exercise 4. Compute the Average of a List of Numbers

```python

arr = [5, 7, 8, 4, 3]
sum = 0
for value in arr:
    sum += value
average = sum / len(arr)
print(sum)

```

## Exercise 5. Iterate Through a List of Dictionaries and Print Each Name

Given a list of dictionaries where each dictionary contains keys like 'name' and 'age', write a Python program that loops through the list and prints the value associated with the 'name' key in each dictionary.

```python
arr = [
    {'name': 'bopha', 'age': 18},
    {'name': 'thida', 'age': 12},
    {'name': 'kanha', 'age': 16},
]
for dics in arr: 
    print(dics{'name'})
```

## Exercise 6. Compute Sum of List Elements

Write a Python function that takes a list of numbers and returns the sum of all its elements.

```python
arr = [5, 7, 8, 4, 3]
sum = 0
for value in arr:
    sum += value
print(sum)
```

## Exercise 7. Print Even Numbers from a List in Python

Iterate through a list of integers and print each even number (i.e., numbers divisible by 2) from the list, preserving the original order.

```python
arr = [5, 7, 8, 4, 3]
for value in arr:
    if value % 2 == 0:
        print(value)
```

## Exercise 8. Find the Minimum Number in a List

Write a Python function that scans through a list of numerical values and identifies the smallest one—mirroring the behavior of Python’s built-in min() function without actually using it.

```python

arr = [10, 40, 20, 4, 3]

min = arr[0]
for value in arr:
    if value < min:
        min = value
print(min)
```

## Exercise 9

Move the First 1 One Position to the Right in a List

```python

arr = [0, 0, 1, 0, 0,]

idFound - false
for i in range (len (arr) - 1):
    if arr[i] == 1 and not isFound:
        arr[i]==0
        arr[i+1] = 1
        isFound = True
print (arr)
```


## Exercise 10

Shift a Single 1 One Position to the Left in a Binary Array

```python

arr = [0, 0, 1, 0, 0,]

isFound = false
for i in range (len (arr) - 1):
    if arr[i] == 1 and not isFound:
        arr[i]=0
        arr[i-1] = 1
        isFound = True
print (arr)
```


## Exercise 11. Find the Maximum Value in a List Without Using max()

Write a Python program that scans through a list of numbers and determines the largest value using only loops and conditional statements (no built-in max() function).

```python

arr = [10, 40, 20, 4, 3]

max = arr[0]
for value in att:
    if value in arr:
        max = value
print (max)
```


## Exercise 12. Write as the head of the exercise

Write a Python program that computes the sum of elements in each row of a 2D list and stores these sums in a new list.

```python

arr2D = [
    [1, 2 ,3]
    [4, 5 ,6]
    [7, 8, 9]
]
sum = 0
arr = []
for row in range (len (arr2D)):
    for col in range (len(arr2D [row])):
        sum += arr2D [row][col]
    arr.append(sum)
    sum = 0
print(arr)

```
