# Arithmetic Operations Using Multiple Inheritance in Python

This Python program demonstrates **multiple inheritance** by performing basic arithmetic operations — Addition, Subtraction, and Division — using three classes.

## 🎯 Aim

To write a Python program to calculate **Add, Sub & Division** using **Multiple Inheritance**.

## 🧠 Algorithm

1. **Define `Calculation1` class**
   - Contains `Summation(a, b)` method to return the sum of two numbers.
2. **Define `Calculation2` class**
   - Contains `Subtraction(a, b)` method to return the difference of two numbers.
3. **Define `Derived` class**
   - Inherits from both `Calculation1` and `Calculation2`.
   - Contains `Division(a, b)` method to return the division result.
4. **Input**
   - Prompt the user to enter two numbers.
5. **Process**
   - Create an object of the `Derived` class.
   - Call `Summation`, `Subtraction`, and `Division` methods.
6. **Output**
   - Display the results of the three operations.

## 💻 Program 
# First parent class
class Calculation1:
    def Summation(self, a, b):
        return a + b


# Second parent class
class Calculation2:
    def Subtraction(self, a, b):
        return a - b


# Derived class using multiple inheritance
class Derived(Calculation1, Calculation2):
    def Division(self, a, b):
        return a / b


# Get input from the user
a = float(input("Enter first number: "))
b = float(input("Enter second number: "))

# Create object
obj = Derived()

# Perform calculations
print("Addition:", obj.Summation(a, b))
print("Subtraction:", obj.Subtraction(a, b))

if b != 0:
    print("Division:", obj.Division(a, b))
else:
    print("Division is not possible")
## Output Example

<img width="706" height="182" alt="image" src="https://github.com/user-attachments/assets/3a161b46-8ad2-4c29-ae6f-ef9d51be099f" />

