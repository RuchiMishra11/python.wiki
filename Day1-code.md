# 📘 Day 1 – Python Basics

## ✅ Topics Covered:
- Printing in Python (`print`)
- Variables & Data Types
- Comments
- Operators:
  - Arithmetic
  - Relational
  - Assignment
  - Logical
- Type Conversion & Casting
- Taking Input from User

---

## 🖥️ Python Code Examples:

```python
# Print statements
print("hello world")
print("my name is echii")

# Variables
name = 'echii'
age = 27
marks = 67.5

print("my name is", name, ",", "i am", age, "years old", ".", "I got", marks, "%")

# Data types
print(type(name))
print(type(age))
print(type(marks))

# Types of operators in Python
# Arithmetic operators (+, -, *, /, **, %)
a = 4
b = 2
print(a + b)
print(a - b)
print(a * b)
print(a ** b)
print(a / b)
print(a % b)

# Relational operators (==, !=, >=, <=, <, >)
print(a == b)  # False
print(a != b)  # True
print(a >= b)  # True
print(a > b)   # True
print(a <= b)  # False
print(a < b)   # False

# Assignment operators
c = 4
c += 2
print(c)  # 6
c -= 2
print(c)  # 4
c *= 2
print(c)  # 8
c **= 2
print(c)  # 64
c /= 16
print(c)  # 4
c %= 2
print(c)  # 0

# Logical operators
print(not(True))   # False
print(not(False))  # True
print("And operator:", True and True)    # True
print("And operator:", True and False)   # False
print("And operator:", False and False)  # False
print("Or operator :", True or True)     # True
print("Or operator :", True or False)    # True
print("Or operator :", False or False)   # False

# Practice logical operators with variables
print(not(a != b))                      # False
print(not(a == b))                      # True
print("And operator:", (a != b) and (a >= b))  # True
print("And operator:", (a == b) and (a <= b))  # False
print("And operator:", (a >= b) and (a <= b))  # False
print("Or operator:", (a != b) or (a >= b))    # True
print("Or operator:", (a == b) or (a <= b))    # False
print("Or operator:", (a >= b) or (a <= b))    # True

# Type conversion (automatic)
x = 2.4
y = 4
print(x + y)  # 6.4

# Type casting
e = 3
f = "4"
g = int(f)
print(e + g)

# Taking input in Python
name1 = input("Enter your name: ")
agE = int(input("Enter your age: "))
mark = float(input("Enter your marks: "))
print("welcome", name1, ",", "your age:", agE, ".", "your marks:", mark)
```

---

✅ **Pro Tip:** Practice each section separately to understand operators and type conversions before combining everything.

