# 🐟 Method Overriding-Fish and Shark Class Inheritance in Python

## 🧠 AIM:
To write a Python program that demonstrates class inheritance by creating a parent class `Fish` with a method `type`, and a child class `Shark` that overrides the `type` method.

## 📋 ALGORITHM:

1. Define the `Fish` class with a method named `type()` that prints `"fish"`.
2. Define the `Shark` class as a subclass of `Fish`, and override the `type()` method to print `"shark"`.
3. Create an instance of the `Fish` class named `obj_goldfish`.
4. Create an instance of the `Shark` class named `obj_hammerhead`.
5. Use a `for` loop to iterate over both objects.
6. Within the loop, call the `type()` method using the loop variable.
7. Output will demonstrate method overriding: printing `"fish"` and `"shark"` accordingly.

## 💻 PROGRAM:
```python
# Parent class
class Fish:
    def type(self):
        print("fish")

# Child class
class Shark(Fish):
    def type(self):
        print("shark")

# Create objects
obj_goldfish = Fish()
obj_hammerhead = Shark()

# Using for loop
for obj in (obj_goldfish, obj_hammerhead):
    obj.type()
```

## OUTPUT

<img width="77" height="45" alt="image" src="https://github.com/user-attachments/assets/dfe7214e-0674-4580-8be0-d258ee1b623a" />


## RESULT
The program successfully demonstrates method overriding in Python by defining the same method type() in both the parent and child classes.
