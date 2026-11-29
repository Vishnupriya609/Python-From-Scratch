# **Day 5 – Python Notes 🐍**

## **Loops, for Loop, while Loop & time.sleep()**

### **1. What are Loops?**

Loops are used to execute a block of code repeatedly until a given condition is satisfied or the sequence is completed.

Python has two main types of loops:

1. `for` loop
2. `while` loop

### **2. for Loop**

A `for` loop is used to iterate over a sequence, such as a list, string or range of numbers.

**Syntax:**

```
for variable in sequence:
    # Code to execute
```

**Example 1:**

```
for i in range(5):
    print(i)
```

**Output:**

```
0
1
2
3
4
```

**Example 2:**

```
for i in range(1, 6):
    print("Hello Python")
```

This prints `Hello Python` five times.

**Understanding range():**

| Syntax            | Meaning                               |
| ----------------- | ------------------------------------- |
| `range(5)`        | Numbers from 0 to 4                   |
| `range(1, 6)`     | Numbers from 1 to 5                   |
| `range(1, 10, 2)` | Numbers from 1 to 9, with a step of 2 |

### **3. while Loop**

A `while` loop executes a block of code repeatedly as long as the given condition is True.

**Syntax:**

```
while condition:
    # Code to execute
```

**Example:**

```
count = 1

while count <= 5:
    print(count)
    count += 1
```

**Output:**

```
1
2
3
4
5
```

**Important:**

- A while loop checks the condition before executing the code.
- Update the variable to eventually make the condition False.
- Otherwise, the loop may run infinitely.

### **4. Infinite Loop**

An infinite loop is a loop that continues running because its condition never becomes False.

**Example:**

```
count = 0

while count < 5:
    print(count)
```

Here, `count` is never updated, so the condition always remains True.

### **5. time.sleep() Function**

The `sleep()` function is available in Python's built-in `time` module.

It pauses the execution of a program for a specified number of seconds.

**Syntax:**

```
import time

time.sleep(seconds)
```

**Example:**

```
import time

print("Hello")

time.sleep(2)

print("Welcome to Python")
```

**Output:**

```
Hello
(Waits for 2 seconds)
Welcome to Python
```

### **6. Using time.sleep() with Loops**

We can combine loops with `time.sleep()` to add delays between each execution.

**Example:**

```
import time

for i in range(1, 6):
    print(i)
    time.sleep(1)
```

This prints each number with a one-second delay.

## **Day 5 Mini Project – Countdown Timer ⏳**

**Project Description:**

Create a countdown timer that accepts a starting number from the user and counts down to zero with a one-second delay.



### **Difference between for and while loops**

| for loop                                  | while loop                                       |
| ----------------------------------------- | ------------------------------------------------ |
| Used to iterate over a sequence           | Used while a condition is True                   |
| Often used when iterations are known      | Often used when iterations depend on a condition |
| Uses `range()` frequently                 | Uses a condition                                 |
| Automatically moves to the next iteration | Requires manual updates when using a counter     |

