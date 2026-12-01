# lab1


# GitHub Assignment

def add(a, b):
    return a + b

def subtract(a, b):
    return a - b

def multiply(a, b):
    return a * b
def modulus(a, b):
    if b==0:
        return "cannot divide by zero"
    return a % b

print("Simple Calculator")

num1 = float(input("Enter first number: "))
num2 = float(input("Enter second number: "))

print("Addition:", add(num1, num2))
print("Subtraction:", subtract(num1, num2))
print("Multiplication: ", multiply(num1, num2))
print("Remainder:",modulus(num1, num2))


