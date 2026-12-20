# 🐍 Python OOP: Abstract Class & Method Example

## 🎯 AIM

To create an **abstract class** named `Shape` with an **abstract method** `calculate_area`, and implement this method in two subclasses: `Rectangle` and `Circle`.

---

## 🧠 ALGORITHM

1. **Import ABC module**:
   - Use `from abc import ABC, abstractmethod` to define abstract classes and methods.

2. **Create Abstract Class `Shape`**:
   - Define an abstract method `calculate_area()` with `@abstractmethod`.

3. **Create Subclass `Rectangle`**:
   - Set default values for `length` and `breadth`.
   - Override `calculate_area()` to compute the rectangle area.

4. **Create Subclass `Circle`**:
   - Set default value for `radius`.
   - Override `calculate_area()` to compute the circle area.

5. **Create Objects & Call Methods**:
   - Instantiate `Rectangle` and `Circle`.
   - Call their `calculate_area()` methods.

---

## 💻 Program
```python

from abc import ABC, abstractmethod

# Abstract class
class Shape(ABC):
    @abstractmethod
    def calculate_area(self):
        pass

# Rectangle subclass
class Rectangle(Shape):
    def __init__(self, length=10, breadth=5):
        self.length = length
        self.breadth = breadth

    def calculate_area(self):
        return self.length * self.breadth

# Circle subclass
class Circle(Shape):
    def __init__(self, radius=7):
        self.radius = radius

    def calculate_area(self):
        return 3.14 * self.radius * self.radius

# Create objects
r = Rectangle()
c = Circle()

# Call methods
print("Area of Rectangle:", r.calculate_area())
print("Area of Circle:", c.calculate_area())
```


## Output
<img width="232" height="50" alt="image" src="https://github.com/user-attachments/assets/275834b5-55e7-4880-b964-977b5bac9ebf" />


## Result
The program successfully demonstrates abstraction in Python using an abstract class Shape and its subclasses Rectangle and Circle.

