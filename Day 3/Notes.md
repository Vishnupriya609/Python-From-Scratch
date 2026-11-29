# **Day 3 – Python Notes 🐍**

## **User Input, Type Conversion & Basic Arithmetic Operations**

### **1. User Input (**`input()`**)**

The `input()` function is used to get information from the user while a program is running.

**Example:**

```
name = input("Enter your name: ")print("Hello", name)
```

**Output:**

```
Enter your name: Priya
Hello Priya
```

**Important:** The `input()` function always returns data as a string (`str`).

### **2. Type Conversion**

Type conversion means converting one data type into another.

Common type conversion functions:

| Function  | Purpose             | Example         |
| --------- | ------------------- | --------------- |
| `int()`   | Converts to integer | `int("25")`     |
| `float()` | Converts to decimal | `float("10.5")` |
| `str()`   | Converts to string  | `str(100)`      |
| `bool()`  | Converts to Boolean | `bool(1)`       |

**Example:**

```
age = input("Enter your age: ")age = int(age)print(age + 5)
```

**Output:**

```
Enter your age: 20
25
```

### **3. Basic Arithmetic Operations**

Arithmetic operators are used to perform mathematical calculations.

| Operator | Operation           | Example   | Result |
| -------- | ------------------- | --------- | ------ |
| `+`      | Addition            | `10 + 5`  | 15     |
| `-`      | Subtraction         | `10 - 5`  | 5      |
| `*`      | Multiplication      | `10 * 5`  | 50     |
| `/`      | Division            | `10 / 5`  | 2.0    |
| `//`     | Floor Division      | `10 // 3` | 3      |
| `%`      | Modulus (Remainder) | `10 % 3`  | 1      |
| `**`     | Exponentiation      | `2 ** 3`  | 8      |

### **4. Taking Two Numbers as Input**

```
num1 = int(input("Enter first number: "))num2 = int(input("Enter second number: "))print("Addition:", num1 + num2)print("Subtraction:", num1 - num2)print("Multiplication:", num1 * num2)print("Division:", num1 / num2)
```

### **5. Simple Calculator – Mini Project 🧮**

**Project:** Create a simple calculator that performs addition, subtraction, multiplication and division.



### **6. Practice Tasks**

Try these programs yourself:

1. Ask the user for their name and age, then display a welcome message.
2. Take two numbers and calculate their sum.
3. Convert temperature from Celsius to Fahrenheit.
4. Calculate the area of a rectangle.
5. Calculate the total price of items using quantity and price.
6. Build a simple calculator.



**Day 3 goal:** Understand how to take input, convert data types, perform calculations and build a working calculator.
