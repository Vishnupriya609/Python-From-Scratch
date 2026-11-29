# **Day 4 – Python Notes 🐍**

## **Conditional Statements & Operators**

### **1. Conditional Statements**

Conditional statements are used to make decisions in a Python program based on whether a condition is `True` or `False`.

### **2. if Statement**

The `if` statement executes a block of code when the given condition is True.

```
age = 20

if age >= 18:
    print("Eligible to vote")
```

**Output:**

```
Eligible to vote
```

### **3. if-else Statement**

The `if-else` statement executes one block when the condition is True and another block when it is False.

```
age = 16

if age >= 18:
    print("Eligible to vote")
else:
    print("Not eligible to vote")
```

### **4. if-elif-else Statement**

- `if` – Checks the first condition.
- `elif` – Checks another condition if the previous condition is False.
- `else` – Executes when all conditions are False.

**Example:**

```
marks = 85

if marks >= 90:
    print("Grade A")
elif marks >= 75:
    print("Grade B")
elif marks >= 50:
    print("Grade C")
else:
    print("Fail")
```

**Output:**

```
Grade B
```

### **5. Comparison Operators**

Comparison operators compare two values and return either `True` or `False`.

| Operator | Meaning                  | Example    |
| -------- | ------------------------ | ---------- |
| `==`     | Equal to                 | `10 == 10` |
| `!=`     | Not equal to             | `10 != 5`  |
| `>`      | Greater than             | `10 > 5`   |
| `<`      | Less than                | `5 < 10`   |
| `>=`     | Greater than or equal to | `10 >= 10` |
| `<=`     | Less than or equal to    | `5 <= 10`  |

### **6. Logical Operators**

Logical operators combine or reverse conditions.

| Operator | Meaning                             | Example            |
| -------- | ----------------------------------- | ------------------ |
| `and`    | Both conditions must be True        | `10 > 5 and 8 > 3` |
| `or`     | At least one condition must be True | `10 > 5 or 8 < 3`  |
| `not`    | Reverses the Boolean result         | `not(10 > 5)`      |

**Example:**

```
age = 22

if age >= 18 and age <= 30:
    print("Age is between 18 and 30")
else:
    print("Age is outside the range")
```

### **7. Nested if-else Statements**

A conditional statement inside another conditional statement is called a nested if-else statement.

**Example:**

```
age = 20
has_id = True

if age >= 18:
    if has_id:
        print("Entry allowed")
    else:
        print("ID required")
else:
    print("Entry not allowed")
```

## **Day 4 Mini Project – Number Comparison Tool 🔢**

**Project Description:**

Create a Python program that accepts two numbers from the user and compares them.


