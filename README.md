## Program 1

### Built-in Functions: Binary Conversion

**Aim**

Convert a decimal integer to binary using a Python built-in function.

**Procedure / Algorithm**

1. Read an integer.
2. Use bin() to convert it.
3. Display the binary representation.

**Program**

```python
number = int(input("Enter decimal number: "))
print("Binary:", bin(number))
```

**Sample Output**

```text
Sample input (entered at prompts):
10

Enter decimal number: Binary: 0b1010
```

**Result**

The program successfully demonstrates convert a decimal integer to binary using a Python built-in function.

---

## Program 2

### Functions: Modulo Calculator

**Aim**

Find the remainder when one integer is divided by another using a function.

**Procedure / Algorithm**

1. Define result(a, b).
2. Read integers.
3. Reject a zero divisor.
4. Call the function.
5. Print the remainder.

**Program**

```python
def result(a, b):
    return a % b

a = int(input("Enter first integer: "))
b = int(input("Enter second integer: "))
if b == 0:
    print("Modulo by zero is not allowed")
else:
    print("Remainder:", result(a, b))
```

**Sample Output**

```text
Sample input (entered at prompts):
17
5

Enter first integer: Enter second integer: Remainder: 2
```

**Result**

The program successfully demonstrates find the remainder when one integer is divided by another using a function.

---

## Program 3

### Lambda Function: Addition of Two Numbers

**Aim**

Add two numbers using a lambda expression.

**Procedure / Algorithm**

1. Define a lambda function that adds its two arguments.
2. Read two numbers.
3. Display the sum.

**Program**

```python
add_numbers = lambda a, b: a + b
a = int(input("Enter first number: "))
b = int(input("Enter second number: "))
print("Sum:", add_numbers(a, b))
```

**Sample Output**

```text
Sample input (entered at prompts):
7
8

Enter first number: Enter second number: Sum: 15
```

**Result**

The program successfully demonstrates add two numbers using a lambda expression.

---

## Program 4

### Looping (Patterns): Pascal's Triangle Generator

**Aim**

Generate Pascal’s Triangle for a specified number of rows.

**Procedure / Algorithm**

1. Read row count.
2. Initialize each row to 1.
3. Calculate subsequent values with binomial recurrence.
4. Print each row.

**Program**

```python
rows = int(input("Enter number of rows: "))
for n in range(max(rows, 0)):
    value = 1
    row = []
    for k in range(n + 1):
        row.append(str(value))
        value = value * (n - k) // (k + 1)
    print(" ".join(row))
```

**Sample Output**

```text
Sample input (entered at prompts):
5

Enter number of rows: 1
1 1
1 2 1
1 3 3 1
1 4 6 4 1
```

**Result**

The program successfully demonstrates generate Pascal’s Triangle for a specified number of rows.

---

## Program 5

### Loops: Palindrome Number Checker

**Aim**

Determine whether an integer reads the same forward and backward.

**Procedure / Algorithm**

1. Read the integer.
2. Reverse its digits using a while loop.
3. Compare the reversed integer with the original.
4. Print the outcome.

**Program**

```python
num = int(input("Enter a number: "))
temp = num
reverse = 0
while temp > 0:
    reverse = reverse * 10 + temp % 10
    temp //= 10
if num >= 0 and num == reverse:
    print("Palindrome number")
else:
    print("Not a palindrome number")
```

**Sample Output**

```text
Sample input (entered at prompts):
121

Enter a number: Palindrome number
```

**Result**

The program successfully demonstrates determine whether an integer reads the same forward and backward.

